# Новый год в новом городе — Instagram

Сайт: https://gorbilet-site.github.io/blackfriday-newyear-inst/

Репозиторий: https://github.com/gorbilet-site/blackfriday-newyear-inst

Копия актуального новогоднего лендинга с восемью зимними фотографиями. Версия для Instagram.

## UTM

- utm_source=inst
- utm_medium=stories_TR (регистр сохранён)
- utm_campaign=moscow_newyear_<город>: moscow, spb, kaliningrad, kazan, nn
- utm_content — последний сегмент адреса предложения
- общие кнопки Горбилета: campaign=other_newyear_tr, content=home
- Петербургский гид: content=black-friday-gorbilet; московский: content=ogni-moskvy
- туры из Петербурга: campaign=moscow_newyear_spb

Контакты сообщества ВКонтакте сохранены: https://vk.ru/gorbilet_travel.

Полная таблица размеченных ссылок: link-audit.csv. Проверка: npm run check:links.

## Сборка

Установить зависимости: npm install. Локальная разработка: npm run dev.

GitHub Pages: npm run build:pages. Результат в docs, путь публикации main:/docs. В конфигурации сборки заданы адрес https://gorbilet-site.github.io/blackfriday-newyear-inst и basePath /blackfriday-newyear-inst.

Один HTML-файл со встроенными фотографиями: npm run build:single. Результат novyj-god-v-novom-gorode.html.

Для Windows предусмотрена сборка npm run build:webpack.

Тексты используют неразрывные пробелы после предлогов и союзов. Скрипт npm run typograph сохраняет типографику при последующих изменениях.

Сведения о фотографиях: src/data/offer-photos.json. Зимние варианты имеют суффикс -winter, исходники сохранены рядом. Промпты: project-notes/winter-photo-prompts.json.
