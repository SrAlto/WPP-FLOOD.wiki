# Welcome to the WPP-FLOOD wiki!

Essa ferramenta foi feita com o intuito de testar a biblioteca Selenium. O uso dela de modos equivocados pode resultar um banimento no Whatsapp por Spam! Use apenas para fins de testes.

## Requisitos:

Os requisitos dessa ferramenta é o Selenium: 
> pip install selenium

## Possíveis erros: 

Pode ser que ao executar o programa ele mostre um erro conforme o navegador escolhido. Para isso instale os drives necessários conforme a versão do seu navegador. 

1. Para o Chrome: **Chromedriver**
https://chromedriver.chromium.org/downloads

2. Para o Firefox: **GeckoDriver**
https://github.com/mozilla/geckodriver/releases

## Métodos de uso

-m - Seta a mensagem que deseja enviar. Ex: -m "Hello World"

-n - Seta o nome do grupo/contato que deseja realizar o flood. Ex: -n "Tiago"

-q - Seta a quantidade de mensagens que sera enviada em INTEIRO. Ex: -q 10

-b - Seta o Browser que sera usado (firefox/chrome). Ex: -b firefox

-t - Seta o TIME da mensagem que sera enviada * o time. Ex: -t 1

## Então como deve ficar?

> python wpp_bomb.pyc -m "Hello World" -n "Tiago" -q 100 -b firefox -t 1


