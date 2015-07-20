## API Description

## Retrieve all currencies
GET /api/NBP/Currencies


## Retrieve specific currency by ID
GET /api/NBP/Currency/{id} 

### Parameters
{id} - currency id


## Trend for currency rate for specific date
/api/NBP/RateWithTrendForDateAndCurrency/{id}?date={date}

### Parameters
{id} - currency id
{date} - date in format yyyy-MM-dd