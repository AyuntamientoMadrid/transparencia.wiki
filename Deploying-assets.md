Después de modificar archivos en los ficheros dentro del directorio `/app/assets`, tras deployear los cambios en un entorno de staging/producción se necesita ejecutar las siguientes _rake tasks_ en orden para eliminar los antiguos assets compilados y sustituirlos por los nuevos:

```
RAILS_ENV='[environment_name]' bundle exec rake assets:clean
RAILS_ENV='[environment_name]' bundle exec rake assets:precompile
RAILS_ENV='[environment_name]' bundle exec rake cache:clear
```

