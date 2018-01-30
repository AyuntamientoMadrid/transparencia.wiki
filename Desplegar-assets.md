Después de modificar archivos en los ficheros dentro del directorio `/app/assets`, tras desplegar los cambios en un entorno de staging/producción se necesita ejecutar las siguientes _rake tasks_ en orden para eliminar los antiguos assets compilados y sustituirlos por los nuevos:

```
RAILS_ENV='[environment_name]' bundle exec rake assets:clean       # Elimina assets antiguos compilados
RAILS_ENV='[environment_name]' bundle exec rake assets:precompile  # Compila todos los assets
RAILS_ENV='[environment_name]' bundle exec rake cache:clear        # Limpia la cache de memoria
```

