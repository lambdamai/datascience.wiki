# Настройка рабочего окружения в MS Windows

Оглавление:

- [Python](#python)
- [`pip`](#pip)


## Python

- Скачиваем установщик с [официального сайта](https://www.python.org/)

![главная страница](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/1.png)

![страница скачивания](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/2.png)

- Запускаем установщик с правами администратора

![запуск установщика](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/3.png)

- При установке выбираем опции, как на изображениях (не обязательно, но так гарантируется правильная работа :ok_hand:)

![установка 1](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/4.png)

![установка 2](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/5.png)

![установка 3](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/6.png)

- Проверяем установку
	- Открываем командную строку, водим `python`

![командная строка](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/7.png)

![тест](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/8.png)

----------------

## pip

В теории, в Python 3.x `pip` устанавливается автоматически вместе с самим пайтоном

![стандартный pip](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/9.png)

Однако, если этого не произошло, то это легко исправить:
- скачать [этот](https://bootstrap.pypa.io/get-pip.py) установочный файл
- зайти в папку, куда скачался файл `get-pip.py`
- открыть в ней командную строку
- ввести `python get-pip.py`

![ручная установка pip](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/10.png)

**Готово!**

Теперь установим пару библиотек. Для первого проекта, веб-краулера (паука), нам понадобятся библиотеки `requests` и `BeautyfulSoup4`. Для их установки с помощью `pip`:
- открыть командную строку
- ввести в ней `pip install requests`

![установка библиотеки requests](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/12.png)

- ввести в ней `pip install BeautyfullSoup4`

![установка библиотеки BeautyfullSoup4](https://raw.githubusercontent.com/wiki/lambdamai/lambda-help/pics/11.png)

Большое спасибо [@murych](https://github.com/murych) за написание столь подробной инструкции