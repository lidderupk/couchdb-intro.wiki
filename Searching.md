# Searching using Map/Reduce

```
function (doc) {
  if(doc.country) {
    emit(doc.country, {"first_name":doc.first_name, "last_name":doc.last_name,"country":doc.country});
  }
}
```