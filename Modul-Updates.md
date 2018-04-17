Composer:
1) Versionshinweise durchgehen (aktuelle Version und auch alle, die zwischen der installierten und der aktuellen liegen)
  
2) Wenn es keine Hinweise auf Probleme gibt, Modul updaten über `composer require drupal/<module>:<version>` (exakte Versionsnummer)
  
3) `drush updb --entity-updates` ausführen. Wenn da was ansteht, anschließend `drush cex`
4) Committen: `Updated contrib module <module> to <version>` ([DATABASE UPDATE] kann man noch anhängen, falls zutreffend)