# Конвертер изображений

Веб-приложение для конвертации изображений между различными форматами.

## Функции

- Поддержка форматов: PNG, JPEG, WebP, GIF, BMP, TIFF, ICO, PSD, SVG, EPS, PDF, JP2, TGA, PCX, PPM, PGM, PBM, PNM, SGI, RGB, XBM, XPM, DIB и другие (40+ форматов)
- Drag & Drop интерфейс
- Предпросмотр изображений
- Мгновенная загрузка конвертированного файла
- Адаптивный дизайн для мобильных устройств

## Установка и запуск

1. Создайте виртуальное окружение:
```bash
python -m venv venv
```

2. Активируйте виртуальное окружение:
```bash
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. Установите зависимости:
```bash
pip install -r requirements.txt
```

4. Запустите приложение:
```bash
python app.py
```

5. Откройте браузер и перейдите по адресу: `http://127.0.0.1:5000`

## Использование

1. Выберите изображение с помощью кнопки "Выбрать файл" или перетащите его в область загрузки
2. Выберите формат, в который хотите конвертировать изображение
3. Нажмите кнопку "Конвертировать"
4. Скачайте готовое изображение

## Технологии

- **Backend**: Flask (Python)
- **Frontend**: HTML5, CSS3, JavaScript
- **Styling**: Tailwind CSS
- **Image Processing**: Pillow (PIL)
- **Icons**: Font Awesome

## Ограничения

- Максимальный размер файла: 16MB
- Поддерживаемые форматы на входе: PNG, JPG, JPEG, GIF, BMP, TIFF, WebP, ICO, PSD, SVG, EPS, PDF, JP2, TGA, PCX, PPM, PGM, PBM, PNM, SGI, RGB, XBM, XPM, DIB и другие (40+ форматов)
