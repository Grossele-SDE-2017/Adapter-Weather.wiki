# Adapter Weather Service Wiki!
Uses openweathermap.org to return the actual weather of a location.

Endpoints :
 
`String getWeatherInformationByCity(String city)`

Return a string with weather data for the specified city passed by string.

The result data is formatted as : 

`<Teperature °C>|<Wind speed>|<Clouds percentage>`

