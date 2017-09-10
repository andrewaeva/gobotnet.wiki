## DNS

[DNS Tunneling](http://xgu.ru/wiki/DNS-tunneling)

Работает по схожему принципу, только используется свой протокол.

Все данные возвращаются как TXT запись по запрашиваемому субдомену.

Для кодировки передаваемых данных используется [zBase32](http://philzimmermann.com/docs/human-oriented-base-32-encoding.txt)  

Реализация для Go [github.com/tv42/zbase32](https://github.com/tv42/zbase32)
