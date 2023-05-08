```
# Migrate
docker library-api web python manage.py migrate

# Enter bash in API container
docker exec -it library-api bash

# Load fixtures
python -m manage loaddata users.json
python -m manage loaddata books.json

# Save fixtures
python -m manage dumpdata users --format json -o users.json
python -m manage dumpdata users --format json -o books.json
```