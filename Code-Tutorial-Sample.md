## Tutorial Overview
JavaScript API customizes maps with JavaScript API so the map can display on your own web pages and mobile devices. 
You can quickly start exploring and developing personalized maps with the CurrentWeather JavaScript API.  

The Current Weather JavaScript API features four map types: 

* Pressure
* Station Model
* Aviation
* Temperature

You can modify these maps using layers and styles, controls and events, and various services and libraries.

## Intended Audience
This tutorial is for developers familiar with JavaScript programming and object-oriented programming. 

## Prerequisites
Developers should be familiar with API keys, Google Maps, and JavaScript.

## Steps and Examples
Perform the following steps to a create a map in JavaScript. 

1. Declare a true DOCTYPE within your web application. Example here using the simple HTML5 DOCTYPE shown below: <br><br> `<!DOCTYPE html>` <br> <br>Browsers render content declared with DOCTYPE in "standards mode" which means that your application should be more cross-browser compliant.<br><br> The DOCTYPE is also designed to degrade gracefully; browsers that don't understand it will ignore it, and use "quirks mode" to display their content.
<br>

2. Add the following CSS <style>: 
```css
        <style>
	    html, body{
	      width: 100%;
	      height: 100%;
	      margin: 0;
	      padding: 0;
	    }
	    #map {
	      width: 100%;
	      height: 100%;
	    }
	    .gm-style-iw {
	      text-align: center;
	    }
	 </style> 
 ```
The above CSS declaration indicates that the map container `<div>` (with id map) takes up 100% of the height of the HTML body. You must declare those same percentages in the `<body>` and `<html>` as well.<br>

> 📝 **Note:** Some CSS works within quirks mode is not valid in standards mode. In specific, all percentage-based sizes must inherit from parent block elements, and if any of those ancestors fail to specify a size, they are assumed to be sized at 0 x 0 pixels.
<br>

3. Create a `<div>` element named "map" to hold the map. <br><br> For the map to display on a web page, we must reserve a spot for it. Commonly, we do this by creating a named div element and obtaining a reference to this element in the browser's document object model (DOM). <br><br>
Div example:

	`<div id="map"></div>`
<br>

4. Define a JavaScript function that creates a map in the `<div>`.
<br>

5. Load the Maps JavaScript API using a script tag. <br><br>
The CurrentWeather JavaScript API uses a script tag, which can be added inline in your HTML file or dynamically using a separate JavaScript file.<br><br> 
Inline Loading example:<br><br>
	`<script type="text/javascript" src="https://maps.googleapis.com/maps/api/js"></script>`

### Troubleshooting 
Sometimes a darkened map, or 'negative' Street View image, watermarked with the text "for development purposes only", displays. This behavior typically indicates issues with the API key. In All requests must include a valid API key. The following flow will help troubleshoot API key issues:

<details>

<summary> <b> Are you using an API key?  (click to expand/collapse) </b> </summary> 
<br>
Check if you are using an API key: <br><br>
Your API key will be found here: (appid={API KEY} <br><br>
Example:<br><br>
`https://api.openweathermap.org/data/2.5/weather?zip={ZIPCODE}&units=imperial&appid={API KEY}`

</details>

<details>

<summary> <b> No, I am not using an API key (click to expand/collapse) </b> </summary> 
<br>

1. Log in to your account.
1. Click the API Keys tab on your profile.
1. Click the Generate button on the "API Keys" profile. You API key generates. Generate as many API keys as you’d like. You can also name them individually.

</details>
<br>

If your map is not working:
* Look for typos in the JavaScript language.
* Declare a div element in which the map will appear on the screen.
* Ensure the div element for the map has a height. By default, div elements are created with a height of 0, and are therefore invisible.


## Conclusion
The fully assembled code for the CurrentWeather API displays as follows:

### Fully Assembled Code

```html
        <!DOCTYPE html>
	<html lang="en">
	<head>
	  <meta charset="UTF-8">
	  <title>CurrentWeather</title>
	  <style>
	    html, body{
	      width: 100%;
	      height: 100%;
	      margin: 0;
	      padding: 0;
	    }
	    #map {
	      width: 100%;
	      height: 100%;
	    }
	    .gm-style-iw {
	      text-align: center;
	    }
	  </style>
	  <script type="text/javascript" src="https://maps.googleapis.com/maps/api/js">
	</script>
	    
	// This is just a sample
	
	</head>
	
	<body>

	<div id="map-canvas"></div>

	</body>
	</html>

 ```

## Related Information
|**Type of Information**   |**Link**   |
|:---|:---|
|API Reference|[ProcedureExample 1.pdf](https://github.com/ryan-splan/technicalwritingsamples/files/10168156/ProcedureExample.1.pdf) |
|API Conceptual Guide|[ProcedureExample 1.pdf](https://github.com/ryan-splan/technicalwritingsamples/files/10168156/ProcedureExample.1.pdf)|
|Other Resources|Not Applicable|

Back to [Top](_new#validate-decision-and-pricing-edition-numbers). 