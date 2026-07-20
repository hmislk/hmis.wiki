# Constructors

A constructor is a special method that runs when an object is created with
`new`. It has the same name as the class, no return type, and its job is to
put the new object into a valid initial state.

```java
public class StockDTO implements Serializable {
    private Long id;
    private String itemName;

    // This is a constructor
    public StockDTO(Long id, String itemName) {
        this.id = id;
        this.itemName = itemName;
    }
}
```

This note uses real classes from the HMIS codebase (`com.divudi.core.data.dto.StockDTO`,
`com.divudi.core.entity.BillItem`) to show how constructors are actually used
here, and calls out one project-specific rule that does not apply in most
other Java codebases: **constructors, once added, are never changed.**

## The no-argument (default) constructor

JPA entities and simple DTOs need a no-arg constructor because the
persistence provider (EclipseLink) creates instances via reflection before
populating fields — it cannot call a constructor that requires arguments.

From `com.divudi.core.entity.BillItem`:

```java
public BillItem() {
}
```

If you write **any** other constructor for a class and still need the no-arg
form (e.g. for JPA, or for `new BillItem()` call sites elsewhere), you must
keep this one explicitly — Java only generates a no-arg constructor
automatically when the class defines *no* constructors at all.

## Parameterized constructors

A parameterized constructor lets you build a fully-populated object in one
step instead of calling setters one by one. From `StockDTO`:

```java
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire) {
    this.id = id;
    this.itemName = itemName;
    this.code = code;
    this.genericName = genericName;
    this.retailRate = retailRate;
    this.stockQty = stockQty;
    this.dateOfExpire = dateOfExpire;
}
```

This exact constructor is also used as a **JPQL constructor-expression
target** — see the DTO query pattern below.

## Constructor overloading

A class can declare several constructors with different parameter lists.
Java picks the right one at compile time based on argument count and types.
`StockDTO` has over a dozen overloads because different screens
(pharmacy retail sale autocomplete, wholesale sale, stock adjustment, FEFO
discharge issue, stock count generation, department stock report...) each
need a different, minimal slice of fields for performance. For example:

```java
// Retail sale autocomplete
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire,
                 Double totalStockQty) { ... }

// Wholesale sale autocomplete (different fields, same arity as another overload —
// see the "disambiguation" note below)
public StockDTO(Long stockId, Long itemBatchId, Long itemId, String itemName, String code,
                 String genericName, Double wholesaleRate, Double stockQty,
                 Date dateOfExpire, String batchNo) { ... }
```

Each overload exists because a specific JPQL `SELECT NEW ...` projection
needs a constructor whose parameter list matches its selected columns
exactly (see [Constructors for DTO/JPQL projections](#constructors-for-dtojpql-projections)).

## Constructor chaining with `this(...)`

When one constructor is a superset of another, delegate to the smaller one
with `this(...)` instead of repeating field assignments. `this(...)` must be
the first statement in the constructor body. From `StockDTO`:

```java
// Base constructor
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire) {
    this.id = id;
    this.itemName = itemName;
    this.code = code;
    this.genericName = genericName;
    this.retailRate = retailRate;
    this.stockQty = stockQty;
    this.dateOfExpire = dateOfExpire;
}

// Adds one more field on top of the base constructor
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire,
                 Boolean allowFractions) {
    this(id, itemName, code, genericName, retailRate, stockQty, dateOfExpire);
    this.allowFractions = allowFractions;
}
```

`StockDTO` also uses chaining to normalize types — a `double`-primitive
overload delegates to the `Double`-wrapper overload so the field-assignment
logic exists in exactly one place:

```java
// Primitive double variant for strict EclipseLink type matching
public StockDTO(Long stockId, Long itemBatchId, Long itemId, String itemName, String code,
                 String genericName, double retailRate, double stockQty, Date dateOfExpire) {
    this(stockId, itemBatchId, itemId, itemName, code, genericName,
         (Double) retailRate, (Double) stockQty, dateOfExpire);
}
```

## 🚨 HMIS rule: never modify an existing constructor — only add

This is a project-specific rule, not a general Java rule, and it is the most
important thing to internalize from this note:

> **Never change the parameter list, types, or removal of an existing
> constructor.** Other code — controllers, JPQL `SELECT NEW` strings, other
> callers — depends on that exact signature. If you break it, you get a
> compile error at best, and a silently-wrong JPQL projection at worst.
> Instead, **add a new constructor** for the new use case, and have it
> delegate to the existing one with `this(...)` when possible.

```java
// ✅ KEEP existing constructor intact — do not touch this
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire) {
    // ... original body, never edited ...
}

// ✅ ADD a new constructor for the new use case
public StockDTO(Long id, String itemName, String code, String genericName,
                 Double retailRate, Double stockQty, Date dateOfExpire,
                 Double totalStockQty) {
    this.id = id;
    this.itemName = itemName;
    this.code = code;
    this.genericName = genericName;
    this.retailRate = retailRate;
    this.stockQty = stockQty;
    this.dateOfExpire = dateOfExpire;
    this.totalStockQty = totalStockQty;
}
```

**Watch out for same-arity overload collisions.** Two constructors with the
same number and general shape of parameters can be ambiguous or can silently
bind to the wrong overload at runtime when EclipseLink builds a DTO via
reflection (it matches by argument count first). `StockDTO`'s wholesale
autocomplete constructor is disambiguated from an existing 9-arg retail
constructor with a trailing `batchNo` parameter specifically so the two
don't collide:

```java
// Retail (9 args)
public StockDTO(Long stockId, Long itemBatchId, Long itemId, String itemName, String code,
                 String genericName, Double retailRate, Double stockQty, Date dateOfExpire) { ... }

// Wholesale — trailing batchNo makes this 10 args, avoiding ambiguity with the retail one
public StockDTO(Long stockId, Long itemBatchId, Long itemId, String itemName, String code,
                 String genericName, Double wholesaleRate, Double stockQty,
                 Date dateOfExpire, String batchNo) { ... }
```

Similarly, never add two constructors of the same arity that differ only in
a numeric wrapper type (e.g. one with `Double total` and another with
`BigDecimal total`) — EclipseLink matches by argument count first and may
bind the wrong one, silently reintroducing bugs. Keep exactly one
constructor per arity.

## Constructors for DTO/JPQL projections

The main reason HMIS DTOs accumulate so many constructor overloads is the
**"SELECT NEW" JPQL pattern**: instead of loading full entities and manually
copying fields into a DTO in a loop, JPQL constructs the DTO directly at the
database layer by calling a matching constructor:

```java
String jpql = "SELECT new com.divudi.core.data.dto.StockDTO("
    + "s.id, s.itemBatch.item.name, s.itemBatch.item.code, "
    + "s.itemBatch.retailsaleRate, s.stock, s.itemBatch.dateOfExpire, "
    + "s.itemBatch.batchNo, s.itemBatch.purcahseRate, s.itemBatch.wholesaleRate) "
    + "FROM Stock s WHERE ...";

List<StockDTO> dtos = (List<StockDTO>) facade.findLightsByJpql(jpql, params, TemporalType.TIMESTAMP);
```

For this to work, `StockDTO` must have a constructor whose parameter types
and order match the selected columns **exactly** — this is why the class has
so many overloads instead of one flexible one. A few rules that follow
directly from this:

- **Match wrapper types to the entity's field type.** If the entity field is
  primitive `double`, the constructor parameter must be `double` or `Double`
  — never `BigDecimal`. EclipseLink builds the DTO via reflective
  `Constructor.newInstance(...)` and does not perform numeric conversions
  like `Double` → `BigDecimal`.
- **Prefer wrapper types** (`Boolean`, `Integer`, `Long`, `Double`) over
  primitives in DTO constructors for null-safety, since JPQL projections over
  nullable/left-joined columns can produce `null`.
- **Don't traverse nullable relationships inside the constructor call** (e.g.
  `b.cancelledBill.createdAt`) — if the relationship is `null` for any row,
  the entire query silently returns zero rows. Use a `LEFT JOIN` with
  `COALESCE(...)` instead.

See `developer_docs/dto/implementation-guidelines.md` in the main repository
for the full set of DTO/JPQL rules this constructor pattern is built on.

## Summary

| Concept | HMIS example |
|---|---|
| No-arg constructor | `BillItem()` — required for JPA entity instantiation |
| Parameterized constructor | `StockDTO(Long id, String itemName, ...)` |
| Overloading | `StockDTO` has 15+ constructors for different screens/queries |
| Chaining with `this(...)` | `allowFractions` overloads delegating to their base constructor |
| Project rule | Never change an existing constructor's signature — add a new one |
| DTO/JPQL projection constructor | `SELECT new ...StockDTO(...)` must match a constructor exactly |
