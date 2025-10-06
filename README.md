# Кастомизация шаблона компонента bitrix:news

Изменен вид news.detail и news.list + добавлены разделы.
За основу брался шаблон .default.


## Разделы

В файле my-news/news.php добавлен код для вывода разделов, если они есть:
```
$sections = CIBlockSection::GetList(
    ['SORT' => 'ASC'],
    ['IBLOCK_ID' => $arParams['IBLOCK_ID'], 'ACTIVE' => 'Y', 'DEPTH_LEVEL' => 1],
    false,
    ['ID', 'NAME', 'SECTION_PAGE_URL']
);

if ($sections->SelectedRowsCount() > 0): ?>
    <div class="news-sections">
        <?while ($section = $sections->GetNext()):?>
            <a href="<?=$section['SECTION_PAGE_URL']?>" class="news-section-item">
                <?=$section['NAME']?>
            </a>
        <?endwhile;?>
    </div>

<?php else: ?>
```
Если их нет, то выполняется изначальный код (вывод всех новостей с помощью news.list).

В эту же папку добавлен файл my-news/style.css со стилями для разделов.

## Изменения news.detail и news.list

Изменены файлы my-news/bitrix/news.detail/.default/template.php и my-news/bitrix/news.detail/.default/style.css.
Изменены файлы my-news/bitrix/news.list/.default/template.php и my-news/bitrix/news.list/.default/style.css.
