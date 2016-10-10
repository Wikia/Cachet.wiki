# blank page?

`chmod -R 664 storage`

# Tests are failing?

try:

```
php artisan clear-compiled
php artisan cache:clear
php artisan route:clear
php artisan config:clear
php artisan config:cache
php artisan route:cache
./vendor/bin/phpunit
```