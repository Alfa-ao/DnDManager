# DnDManager

DND Менеджер по перетаскиванию/растягиванию окон (Виджеты). Аллоды Онлайн.

## Подключение

[**ForgePackage**](https://github.com/Alfa-ao/ForgePackage)

```
require Alfa-ao/DnDManager
```

## Пример кода

```lua
DnDManager:Init() -- Необязательно, если параметры не передаются.

DnDManager:Register( wtPanel, { saveToConfig = true } )

DnDManager:Register( wtPanel2, { 
    wtReacting = wtHeader,
    saveToConfig = true, 
    cursor = "drag" 
} )

-- CoreScripts TWidget
mainForm.wtTextContainer:Register { saveToConfig = true }

```

## Список изменений

Лог изменений **[тык](https://github.com/Alfa-ao/DnDManager/blob/main/CHANGELOG.md)**

---

[Справочник](https://github.com/Alfa-ao/DnDManager/wiki)