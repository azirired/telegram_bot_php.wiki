Welcome to the telegram_bot_php wiki!

#Call telegram mesej

Ada 2 kaedah untuk call mesej menggunakan telegram bot API.

*    Long polling(getupdates)

Kaedah pull data dari server Telegram. 

https://api.telegram.org/bot<token>/getUpdates. 

Contoh : 

https://api.telegram.org/bot123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11/getUpdates (boleh taip terus pada web browser dan json data akan dipaparkan.)

PHP : 
    


*    webhook

