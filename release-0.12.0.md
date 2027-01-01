## RustPlanetX 0.12.0

Откройте «Земля сейчас» → «Атмосфера NASA GEOS-FP». Выберите один из девяти глобальных слоёв. Доступны пыль, морская соль, чёрный и органический углерод, сульфаты, нитраты, суммарная оптическая толща аэрозолей, водяной пар и осадки.

Выберите дату за последние 30 суток или включите прогноз на пять суток от запуска модели. Каждый прогноз содержит 40 кадров с шагом три часа. Время указано в UTC. Для анимации задайте начало, конец и скорость. Прозрачность слоя можно менять во время просмотра.

При подключении к RustGIS текущий кадр можно добавить в проект как числовой растр. Нужен доступ к серверу NASA. Предварительно скачивать архив не требуется.

## English

Open Earth now → NASA GEOS-FP atmosphere. Explore nine global fields covering aerosols, water vapor and precipitation. Browse 30 days of analysis or animate 40 three-hour frames spanning five days from model initialization. Adjust the period, playback speed and opacity. Times are UTC.

Send the displayed field to the connected RustGIS project as a numeric raster. Frames load on demand from NASA GMAO.
