# EDA-kicksharing
EDA analysis of kicksharing-dataset with expressed hypotheses and presentation

## Project Overview
This notebook contains an exploratory data analysis (EDA) of the KickSharing dataset, which includes approximately 397,000 scooter ride records with 20+ features related to user demographics, ride details, pricing, and timing.

## You can see the [Presentation with hypotheses](https://docs.google.com/presentation/d/1YPFGCw2igwgix2TyaQaTSOvtPFQ5rqBLYCLvc4GeV9A/edit?usp=sharing) <- here

## Dataset Description
The dataset contains scooter sharing trip records with the following characteristics:
- **Records**: 396,749 trips
- **Features**: 20 columns
- **Time period**: July-October 2024

## Key Features Analyzed

### 1. **User Demographics**
- Gender distribution (M/F)
- Age distribution (ages 17-77)
- Education level categories (UGR, GRD, etc.)
- Marital status (DIV, MAR, UNM, etc.)
- Regional distribution (85+ Russian regions)

### 2. **Trip Details**
- Distance traveled (km)
- Trip duration (calculated from start/end timestamps)
- Transport models (14 different scooter models)
- Pricing components:
  - Minute cost (various rates: 4.99-8.99 RUB/min)
  - Activation cost (30.0-50.0 RUB)
  - Hold amount (300.0 RUB)
  - Nominal price (final trip cost)

### 3. **Temporal Analysis**
- Daily ride frequency patterns
- Hourly distribution of rides
- Day-of-week patterns
- Time zone adjustments (5 different zones)

### 4. **Financial Analysis**
- Nominal price distribution
- Loyalty accruals (cash and bonus)
- Relationship between trip duration and cost (for trips under 1 hour)

## Data Quality Assessment

### Missing Values
- **High missingness**: Loyalty accrual bonus (94.5%), education level (52.1%), marital status (45.1%)
- **Moderate missingness**: Region data (8.6%), loyalty accrual RUB (7.5%)
- **Complete data**: Trip timestamps, pricing, distance, duration

### Data Processing
- Date columns converted to datetime format
- Trip duration calculated (seconds and minutes)
- Time-based features extracted (hour, day, etc.)

## Visualizations Included
1. Demographic distributions (gender, age, education, region)
2. Daily ride count trends
3. Heatmap of rides by day of week and hour
4. Nominal price distribution analysis
5. Duration-price correlation analysis (for trips < 1 hour)

## Technical Implementation
- **Libraries**: pandas, numpy, matplotlib, seaborn
- **Data handling**: Efficient datetime parsing, missing value analysis
- **Visualization**: Clean, publication-ready plots with consistent styling

## Source
This analysis is based on **[T-Bank Dataset #9: "Scooter Rides"](https://dano.hse.ru/data2024)** from the KickSharing service, representing urban micromobility patterns in Russian regions.

## Potential Applications
- Demand forecasting for scooter deployment
- Dynamic pricing optimization
- User segmentation and marketing
- Operational efficiency improvements
- Service area expansion planning

# Русская версия

## Обзор проекта
Данный ноутбук содержит исследовательский анализ данных (EDA) датасета KickSharing, который включает примерно 397,000 записей о поездках на самокатах с более чем 20 признаками, относящимися к демографии пользователей, деталям поездок, ценообразованию и времени.

## Вы можете ознакомиться с [презентацией с гипотезами](https://docs.google.com/presentation/d/1YPFGCw2igwgix2TyaQaTSOvtPFQ5rqBLYCLvc4GeV9A/edit?usp=sharing) <- здесь

## Описание датасета
Датасет содержит записи о поездках на самокатах со следующими характеристиками:
- **Записей**: 396,749 поездок
- **Признаков**: 20 столбцов
- **Временной период**: июль-октябрь 2024

## Анализируемые ключевые признаки

### 1. **Демография пользователей**
- Распределение по полу (М/Ж)
- Распределение по возрасту (17-77 лет)
- Уровень образования (UGR, GRD и др.)
- Семейное положение (DIV, MAR, UNM и др.)
- Региональное распределение (85+ регионов России)

### 2. **Детали поездок**
- Пройденное расстояние (км)
- Длительность поездки (рассчитана по времени начала/окончания)
- Модели транспорта (14 различных моделей самокатов)
- Компоненты ценообразования:
  - Стоимость минуты (различные тарифы: 4.99-8.99 RUB/мин)
  - Активационная стоимость (30.0-50.0 RUB)
  - Сумма холда (300.0 RUB)
  - Номинальная цена (итоговая стоимость поездки)

### 3. **Временной анализ**
- Паттерны частоты поездок по дням
- Распределение поездок по часам
- Паттерны по дням недели
- Корректировки часовых поясов (5 разных зон)

### 4. **Финансовый анализ**
- Распределение номинальной цены
- Начисления по программе лояльности (деньги и бонусы)
- Связь между длительностью поездки и стоимостью (для поездок до 1 часа)

## Оценка качества данных

### Пропущенные значения
- **Высокий процент пропусков**: Бонусные начисления лояльности (94.5%), уровень образования (52.1%), семейное положение (45.1%)
- **Умеренные пропуски**: Региональные данные (8.6%), денежные начисления лояльности (7.5%)
- **Полные данные**: Временные метки поездок, цены, расстояние, длительность

### Обработка данных
- Столбцы с датами преобразованы в формат datetime
- Рассчитана длительность поездки (секунды и минуты)
- Извлечены временные признаки (час, день и т.д.)

## Включенные визуализации
1. Демографические распределения (пол, возраст, образование, регион)
2. Тренды количества поездок по дням
3. Тепловая карта поездок по дню недели и часу
4. Анализ распределения номинальной цены
5. Анализ корреляции между длительностью и ценой (для поездок < 1 часа)

## Техническая реализация
- **Библиотеки**: pandas, numpy, matplotlib, seaborn
- **Обработка данных**: Эффективный парсинг дат, анализ пропущенных значений
- **Визуализация**: Чистые, готовые к публикации графики с единым стилем

## Источник
Данный анализ основан на **[T-Bank Датасете №9: "Поездки на самокатах"](https://dano.hse.ru/data2024)**, представляющего паттерны городской микромобильности в регионах России.

## Потенциальные применения
- Прогнозирование спроса для размещения самокатов
- Оптимизация динамического ценообразования
- Сегментация пользователей и маркетинг
- Улучшение операционной эффективности
- Планирование расширения зоны обслуживания