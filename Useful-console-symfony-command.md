список всех возможных сервисов предоставляющих интефейс для автомонтирования
`php bin/console debug:autowiring --all`

все сервисы
`php bin/console debug:container`


`php bin/console debug:container --parameters`


`php bin/console debug:config framework cache`

This shows us all of the functions and filters from Twig
`php bin/console debug:twig`

env vars
`php bin/console debug:dotenv`

работа с secrets
`php bin/console secrets:list`
`php bin/console secrets:list --reveal`


создать команду
`php bin/console make:command`, потребуется установить `composer require maker --dev`

