# Experimental

> ⚠️ The things on this page work in the toolkit, but they are **not fully tested in the game yet**. Use them at
> your own risk, keep **Restore original** in mind, and please report what you find in
> [Issues](https://github.com/GammaAleph/hwbt-toolkit/issues) (tick *Save a log file…* and attach the log).

🇷🇺 [Русская версия ниже](#русская-версия)

## Textures more than 2× the original resolution

Replacement textures larger than **2× the original width or height** (for example a 1024×512 texture replaced by
anything above 2048×1024) are **not fully tested**. They **may cause the game to crash**.

* A texture 2× the original per side already uses **4× the memory**. The game is a 32-bit program with 2 GB of
  memory, and the engine may use fixed-size buffers.
* If the game crashes after installing big textures, try smaller versions first (2× or less), and check that the
  replacement keeps the original's proportions.
* Xbox 360 menu textures are stored padded (for example a 1280×720 picture inside a 2048×1024 texture). Do not put
  them into the PC game as they are.

## Archives larger than 2 GB

An `ARCHIVE0.AR` larger than **2 GB is not fully tested**. The engine most likely uses 32-bit offsets, so files
stored past 2 GB may fail to load. Every installation reports the archive size in the log.

**If the game crashes and the archive is larger than 2 GB, rebuilding the archive may help:** tick
**Rebuild the archive when installing** and install the mods again. In this mode the archive is written anew
**without** the replaced files, so it is smaller. Normal installation appends the new files and the replaced
originals stay inside, unused. The untouched original archive is kept as `ARCHIVE0.AR.hwbt_original`, and
**Restore original** puts it back byte-for-byte. Rebuilding needs free disk space for one more archive (about
1.4 GB for `Data` and 0.7 GB for `lData`).

The rebuild itself was tested: every file that is not replaced stays byte-for-byte identical, and restoring
returns the exact original archive.

## Replacing car models

Replacing car models in the game is **not tested**. This means replacing whole car banks (`<CAR>_LOD0_GRA.ARC`,
`<CAR>_LODX_GRA.ARC`) with other ones, for example with a car bank from another car or from another version of
the game.

The 3D models themselves can be **exported** (*Unpack and decompile* writes `models\<BANK>.obj` + `.mtl` for
Blender, and there is the **Models ARC → OBJ…** button), but **importing edited models back is not supported yet**.

---

## Русская версия

> ⚠️ Всё на этой странице работает в программе, но **в игре протестировано не до конца**. Используйте на свой
> риск, помните про **«Вернуть оригинал»** и, пожалуйста, сообщайте о результатах в
> [Issues](https://github.com/GammaAleph/hwbt-toolkit/issues) (включите *«Сохранять лог…»* и приложите лог).

### Текстуры больше оригинала более чем в 2 раза по разрешению

Текстуры-замены больше **2× от ширины или высоты оригинала** (например, текстура 1024×512, заменённая на что-то
больше 2048×1024) **протестированы не до конца** и **могут приводить к вылетам игры**.

* Текстура в 2 раза больше по стороне уже занимает **в 4 раза больше памяти**. Игра — 32-битная программа с 2 ГБ
  памяти, и в движке могут быть буферы фиксированного размера.
* Если игра вылетает после установки больших текстур, сначала попробуйте уменьшенные версии (2× и меньше) и
  проверьте, что пропорции совпадают с оригиналом.
* Интерфейсные текстуры Xbox 360 хранятся с дополнением (например, картинка 1280×720 внутри текстуры 2048×1024).
  Не вставляйте их в PC-версию как есть.

### Архив больше 2 ГБ

`ARCHIVE0.AR` больше **2 ГБ протестирован не до конца**. Скорее всего, движок использует 32-битные смещения, и
файлы, лежащие дальше 2 ГБ, могут не загрузиться. Размер архива пишется в журнал при каждой установке.

**Если игра вылетает, а архив больше 2 ГБ, возможно, поможет пересборка архива:** отметьте
**«Пересобирать архив при установке»** и установите моды заново. В этом режиме архив собирается заново **без**
заменённых файлов и становится меньше. При обычной установке новые файлы дописываются в конец, а заменённые
оригиналы остаются внутри. Нетронутый оригинал архива сохраняется как `ARCHIVE0.AR.hwbt_original`, а
**«Вернуть оригинал»** возвращает его байт-в-байт. Для пересборки нужно свободное место ещё на один архив (около
1,4 ГБ для `Data` и 0,7 ГБ для `lData`).

Сама пересборка проверена: все незаменённые файлы остаются байт-в-байт такими же, а откат возвращает точно
исходный архив.

### Замена моделей автомобилей

Замена моделей машин в игре **не протестирована**. Речь о замене целых банков машин (`<МАШИНА>_LOD0_GRA.ARC`,
`<МАШИНА>_LODX_GRA.ARC`) другими, например банком другой машины или из другой версии игры.

Сами 3D-модели можно **выгрузить** («Распаковать и декомпилировать» пишет `models\<БАНК>.obj` + `.mtl` для
Blender, есть и кнопка **«Models ARC → OBJ…»**), но **вставлять изменённые модели обратно пока нельзя**.
