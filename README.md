# Tidy Tabs
Sort your tabs using Firefox's local AI but make it look awesome!

## Форк EvilBorsch: вкладки на любом языке

Исходный мод группирует моделью `Mozilla/smart-tab-embedding`, которая обучена только на английском
(сам Firefox включает свои умные группы лишь при английском интерфейсе). Русские вкладки она
различает случайно: метла собирала пару вроде «Телемост + Яндекс» с именем из хвоста заголовка и
оставляла россыпью очевидные группы. Что изменено (ветка `eb/main`):

- Модель эмбеддингов — многоязычная `Xenova/paraphrase-multilingual-MiniLM-L12-v2` (около 118 МБ,
  скачивается один раз, работает локально во встроенном движке Firefox).
- Текст вкладки — заголовок и очищенный адрес: путь раскодирован, id видео, хеши и служебные
  параметры выброшены, из запроса остаётся только поисковая строка.
- Кластеризация со средней связью вместо жадного прохода: результат не зависит от порядка вкладок.
  Готовые группы участвуют в ней же, новые вкладки попадают туда, где среднее сходство выше.
- Имя группы — общие слова заголовков («YouTube», «Яндекс», «Ася Казанцева»); для английских групп
  без общих слов — прежняя модель `smart-tab-topic`; для остальных — слово из заголовков, ближайшее
  по смыслу к группе.

Пороги подобраны на наборах вкладок с ожидаемыми группами (русские, английские, смешанные, на
разные темы, повторная сортировка с готовыми группами). Sine берёт моды из ветки `main`, поэтому
этот форк ставится из `eb/main` установщиком `EvilBorsch/zen-browser-setup`, а автообновление мода
в Sine выключено.

## Features
- AI tab sorting into topic groups, 100% local (no cloud)
- Matches tabs into your existing groups before creating new ones
- Smart group names + automatic group icons
- Workspace suggestions: persistent sidebar card, click a row to move the tab
- One-click sort button with fast local-model warmup

## Demo
<video src="./demo.mp4" controls muted loop playsinline width="100%"></video>

[Watch the demo](./demo.mp4)

<p align="center">
  <img width="164" height="1020" alt="image" src="https://github.com/user-attachments/assets/88ca1f8c-182c-459b-8a7a-e596b8e833c0" />
</p>
