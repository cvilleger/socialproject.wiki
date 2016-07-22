    php app/console doctrine:database:drop --force
    php app/console doctrine:database:create
    php app/console doctrine:migrations:migrate -n
    php app/console doctrine:fixtures:load --append
