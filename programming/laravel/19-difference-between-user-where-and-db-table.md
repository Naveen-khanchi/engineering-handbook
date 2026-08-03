# Difference between User::where() and DB::table()

## Source Notes

### Query Builder

- User::where():
- Uses Eloquent Model.
- Returns model objects.
- Supports relationships and ORM features.
- DB::table():
- Uses Query Builder.
- Directly works with database tables.
- More lightweight.
