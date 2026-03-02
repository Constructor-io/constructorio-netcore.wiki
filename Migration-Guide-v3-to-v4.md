# Migration Guide v3 to v4

Version 4 replaces the loosely-typed `Dictionary<string, string>` for `FmtOptions` with a strongly-typed `FmtOptions` class. This consolidates several scattered properties (`HiddenFields`, `HiddenFacets`, `ShowHiddenFacets`, `ShowProtectedFacets`) into a single place.

---

### 1. `FmtOptions` type change

**Affected:** `SearchRequest`, `BrowseRequest`, `BrowseItemsRequest`, `AutocompleteRequest`, `RecommendationsRequest`, `BrowseFacetsRequest`, `BrowseFacetOptionsRequest`, `IPlpRequest`

The `FmtOptions` property changed from `Dictionary<string, string>` to the new `FmtOptions` class.

Before:

```csharp
var request = new SearchRequest("shoes")
{
    FmtOptions = new Dictionary<string, string>
    {
        { "groups_max_depth", "2" },
        { "groups_start", "current" },
    },
};
```

After:

```csharp
var request = new SearchRequest("shoes")
{
    FmtOptions = new FmtOptions
    {
        GroupsMaxDepth = 2,
        GroupsStart = "current",
    },
};
```

---

### 2. `HiddenFields` and `HiddenFacets` moved into `FmtOptions`

**Affected:** `SearchRequest`, `BrowseRequest`, `BrowseItemsRequest`, `AutocompleteRequest`, `IPlpRequest`

The top-level `HiddenFields` and `HiddenFacets` properties have been removed. Use `FmtOptions.HiddenFields` and `FmtOptions.HiddenFacets` instead.

Before:

```csharp
var request = new BrowseRequest("Color", "Blue")
{
    HiddenFields = new List<string> { "price_us", "price_ca" },
    HiddenFacets = new List<string> { "internal_score" },
};
```

After:

```csharp
var request = new BrowseRequest("Color", "Blue")
{
    FmtOptions = new FmtOptions
    {
        HiddenFields = new List<string> { "price_us", "price_ca" },
        HiddenFacets = new List<string> { "internal_score" },
    },
};
```

---

### 3. `ShowHiddenFacets` and `ShowProtectedFacets` moved into `FmtOptions`

**Affected:** `BrowseFacetsRequest`, `BrowseFacetOptionsRequest`

The top-level `ShowHiddenFacets` and `ShowProtectedFacets` boolean properties have been removed. Use `FmtOptions.ShowHiddenFacets` and `FmtOptions.ShowProtectedFacets` instead.

Before:

```csharp
var request = new BrowseFacetsRequest
{
    ShowHiddenFacets = true,
    ShowProtectedFacets = true,
};
```

After:

```csharp
var request = new BrowseFacetsRequest
{
    FmtOptions = new FmtOptions
    {
        ShowHiddenFacets = true,
        ShowProtectedFacets = true,
    },
};
```

---

### 4. `FmtOptions` added to `RecommendationsRequest`

`RecommendationsRequest` now supports `FmtOptions`, enabling formatting control for recommendation results:

```csharp
var request = new RecommendationsRequest("pod_name")
{
    FmtOptions = new FmtOptions
    {
        Fields = new List<string> { "title", "image_url" },
        GroupsMaxDepth = 1,
    },
};
```

---

### 5. `FmtOptions` class reference

All properties are optional (`null` by default). Only non-null values are sent on the wire.

| Property               | Type           | Description                                                            |
| ---------------------- | -------------- | ---------------------------------------------------------------------- |
| `GroupsMaxDepth`       | `int?`         | Maximum depth of group hierarchy to return                             |
| `GroupsStart`          | `string`       | Starting point for groups (`"current"`, `"top"`, or `"group_id:{id}"`) |
| `Fields`               | `List<string>` | Metadata fields to return                                              |
| `HiddenFields`         | `List<string>` | Hidden metadata fields to return                                       |
| `HiddenFacets`         | `List<string>` | Hidden facets to return                                                |
| `ShowHiddenFields`     | `bool?`        | Whether to show hidden fields                                          |
| `ShowHiddenFacets`     | `bool?`        | Whether to show hidden facets                                          |
| `ShowProtectedFacets`  | `bool?`        | Whether to show protected facets                                       |
| `VariationsReturnType` | `string`       | Variations behavior (`"default"`, `"all"`, or `"matched"`)             |
