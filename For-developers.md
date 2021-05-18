#### Добро пожаловать на Wiki-страницу "Чепухи" для разработчиков!
&nbsp;&nbsp;<img src="https://i.ibb.co/25hP5Cm/IMG-4724.png" width="500">

## Содержание
1. [Графический интерфейс.](#Graphica)

2. [Устройство основного механизма.](#Core)

3. [Звуки в приложении.](#Sound)


## <a name="Graphica"></a> Графический интерфейс.

## <a name="Core"></a> Устройство основного механизма.

## <a name="Sound"></a>  Звуки в приложении.  
Для реализации звуков в игре был создан класс для работы с аудио. Основан на классе **SoundLoader** из **kivy.core.audio**.  
```Python
from kivy.app import App
from kivy.core.audio import SoundLoader
from kivy.uix.boxlayout import BoxLayout
from audioAdapter import AudioAdapter
```

Реализованы методы по установке определенного уровня громкости(от 0 до 1), повышения громкости (на 10%) и уменьшения громкости (на 10%), старта проигрывания музыки и ее остановки. Для работы необходимо создать экземпляр данного класса, передав в аргументы конструктора два аргумента: первый - путь к желаемому музыкальному файлу, который будет связан с данным объектом, второй аргумент - булевое значение, которое отвечает за то, будет ли музыкальный файл проигрываться заново при достижении конца.

```Python
class AudioAdapter:
    def __init__(self, music_file, loop):
        self.pause_time = 20
        self.sound = SoundLoader.load(music_file)
        if self.sound:
            self.sound.loop = loop
        else:
            raise Exception("Не удалось загрузить музыкальный файл")

    def play_music(self):
        if self.sound.state == "play":
            pass
        else:
            self.sound.play()

    def stop_music(self):
        if self.sound.state == "stop":
            pass
        else:
            self.sound.stop()

    def increase_volume(self):
        if self.sound.volume < 0.9:
            self.sound.volume = self.sound.volume + 0.1
        else:
            self.sound.volume = 1

    def reduce_volume(self):
        if self.sound.volume > 0.1:
            self.sound.volume = self.sound.volume - 0.1
        else:
            self.sound.volume = 0

    def set_volume(self, level):
        if level <= 0:
            self.sound.volume = 0
        elif level >= 1:
            self.sound.volume = 1
        else:
            self.sound.volume = level
```  
**Сами звуки были взяты из открытых источников и бесплатных библиотек**
