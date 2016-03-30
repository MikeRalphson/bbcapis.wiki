# [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#locservices-core-js-modules)LocServices Core JS Modules

[![Build Status](https://camo.githubusercontent.com/bf5a3c647e83003a6fdd3e946584f93147330949/68747470733a2f2f7472617669732d63692e6f72672f4242432d4c6f636174696f6e2d53657276696365732f6c6f6373657276696365732d636f72652d6a732e737667)](https://travis-ci.org/BBC-Location-Services/locservices-core-js)

*   [API module](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#api-module)
*   [Preferred Location module](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#preferred-location-module)
*   [Recent Locations module](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#recent-locations-module)
*   [Geolocation module](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#geolocation-module)

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#installation)Installation

The API component is available to install via Bower:

    bower install --save-dev BBC-Location-Services/locator-core-js#0.1.0

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#api-module)API module

Locator CoreJS API module is a library for making requests to the locator API.

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#usage)Usage

To load up a new instance of the API you only need to invoke it's constructor. By default this will route all requests through the `//open.live.bbc.co.uk/locator` endpoint.

    var api = new locator.core.API();

The API uses the open endpoints for it's requests if you pass an optional `{env: "test"}` to the constructor:

<table>

<thead>

<tr>

<th>Env</th>

<th>URL</th>

</tr>

</thead>

<tbody>

<tr>

<td>int</td>

<td>//open.int.bbc.co.uk/locator</td>

</tr>

<tr>

<td>test</td>

<td>//open.test.bbc.co.uk/locator</td>

</tr>

<tr>

<td>stage</td>

<td>//open.stage.bbc.co.uk/locator</td>

</tr>

<tr>

<td>live (default)</td>

<td>//open.live.bbc.co.uk/locator</td>

</tr>

</tbody>

</table>

For example if we wanted to route all requests through the stage environment: `https://open.stage.bbc.co.uk/locator`

    var api = new locator.core.API({ env: "stage" });

If you want to pass all requests to a separate domain, then you can optionally pass a `{ domain: "https://api.test.bbc.co.uk/locator" }` option to the constructor.

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#options--parameters)Options / parameters

All 4 endpoint requests, `getLocation`, `search`, `autoComplete` and `reverseGeocode` should at the very least have a `success` callback passed to them to get access to the data returned by the endpoint. You can also pass an optional `error` method to handle any errors returned by the locator endpoint.

You may also pass some optional parameters to the endpoints such as:

<table>

<thead>

<tr>

<th>Name</th>

<th>Type</th>

<th>Default</th>

<th>Description</th>

</tr>

</thead>

<tbody>

<tr>

<td>language</td>

<td>text</td>

<td>EN</td>

<td>The language to search in and return.</td>

</tr>

<tr>

<td>start</td>

<td>number</td>

<td>0</td>

<td>The start index.</td>

</tr>

<tr>

<td>rows</td>

<td>number</td>

<td>10</td>

<td>The maximum number of rows to return.</td>

</tr>

<tr>

<td>filter</td>

<td>text</td>

<td>The filter to apply to the search. Valid values are domestic and international.</td>

</tr>

<tr>

<td>countries</td>

<td>text</td>

<td>The countries to filter by.</td>

</tr>

<tr>

<td>place-types</td>

<td>text</td>

<td>The place types to filter by.</td>

</tr>

<tr>

<td>vv</td>

<td>number</td>

<td>1</td>

<td>The version of the XML/JSON to return. vv should be set to 2 for new clients.</td>

</tr>

</tbody>

</table>

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#location)Location

Retrieve a single location object via it's GeonameID or Postcode.

    api.getLocation(2643743, {
      success: function(data) {
        console.log(data);
      },
      error: function(event) {
        console.log("Error handler: ", event);
      }
    });

This returns the following location object:

    {
      location: {
        admin1: {
          id: 2634895,
          link: "locations/2634895"
        },
        name: "Wales",
        country: "GB",
        id: "CF5",
        language: "en",
        latitude: 51.47975161228911,
        longitude: -3.2643369828970714,
        name: "CF5",
        placeType: "district",
        timezone: "Europe/London"
      }
    }

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#details)Details

Returns a single location object and it's associates details via it's GeonameID or Postcode.

    api.getLocation(2643743, {
      details: ["news", "tv", "radio"],
      success: function(data) {
        console.log(data);
      }
    });

This returns the following location object with it's details:

    {
      details: [{
        data: {
          name: "South East Wales",
          tld: "southeastwales"
        },
        detailType: "news",
        distance: 15219,
        externalId: "53",
        latitude: 51.61326398374286,
        longitude: -3.234201117489571
      }, ...],
      location: {
        admin1: {
          id: 2634895,
          link: "locations/2634895"
        },
        name: "Wales",
        country: "GB",
        id: "CF5",
        language: "en",
        latitude: 51.47975161228911,
        longitude: -3.2643369828970714,
        name: "CF5",
        placeType: "district",
        timezone: "Europe/London"
      }
    }

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#search)Search

Returns a series of location objects searching on their name and container.

    var api = new API('int');

    api.search('Cardiff', {
      params: {
        rows: 100
      },
      success: function (data) {
        console.log( data );
      }
    });

This returns the following location results:

    {
      metadata: {
        totalResults: 84
      },
      results: [{
        container: "Cardiff",
        country: "GB",
        id: "2653822",
        language: "en",
        latitude: 51.48,
        longitude: -3.18,
        name: "Cardiff",
        placeType: "settlement"
      }, ...]
    }

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#autocomplete)AutoComplete

Returns a series of location objects searching partially on their name.

    api.autoComplete("Card", {
      params: {
        language: "CY"
      },
      success: function(data) {
        console.log(data);
      }
    });

This returns the following location results:

    {
      metadata: {
        totalResults: 30
      },
      results: [{
        container: "Cheshire",
        id: "7298877",
        language: "en",
        name: "Carden"
      }, ...]
    }

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#reversegeocode)ReverseGeocode

Returns a series of location objects based on their proximity to the searched longitude / latitude.

    api.reverseGeocode(51.481581, -3.17909, {
      success: function(data) {
        console.log(data);
      },
      error: function(event) {
        console.log("Error handler: ", event);
      }
    });

This returns the following location results:

    {
      results: [{
        container: "French Guiana",
        distance: 126898.53,
        id: "3382160",
        isWithinContext: true,
        language: "en",
        name: "Cayenne"
      }, ...]
    }

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#cookie)Cookie

Returns a compressed cookie based on the location (geonameID or Postcode) passed in:

    api.getCoolie("CF5", {
      success: function(data) {
        console.log(data);
      }
    });

This returns the following cookie details for use in the locserv cookie:

    {
      type: "location",
      id: "CF5",
      name: "CF5",
      cookie: "1#l1#i=CF5:n=CF5:[email protected]/* <![CDATA[ */!function(t,e,r,n,c,a,p){try{t=document.currentScript||function(){for(t=document.getElementsByTagName('script'),e=t.length;e--;)if(t[e].getAttribute('data-cfhash'))return t[e]}();if(t&&(c=t.previousSibling)){p=t.parentNode;if(a=c.getAttribute('data-cfemail')){for(e='',r='0x'+a.substr(0,2)|0,n=2;a.length-n;n+=2)e+='%'+('0'+('0x'+a.substr(n,2)^r).toString(16)).slice(-2);p.replaceChild(document.createTextNode(decodeURIComponent(e)),c)}p.removeChild(t)}}catch(u){}}()/* ]]> */#i=2071:[email protected]/* <![CDATA[ */!function(t,e,r,n,c,a,p){try{t=document.currentScript||function(){for(t=document.getElementsByTagName('script'),e=t.length;e--;)if(t[e].getAttribute('data-cfhash'))return t[e]}();if(t&&(c=t.previousSibling)){p=t.parentNode;if(a=c.getAttribute('data-cfemail')){for(e='',r='0x'+a.substr(0,2)|0,n=2;a.length-n;n+=2)e+='%'+('0'+('0x'+a.substr(n,2)^r).toString(16)).slice(-2);p.replaceChild(document.createTextNode(decodeURIComponent(e)),c)}p.removeChild(t)}}catch(u){}}()/* ]]> */#1=wa:2=w:3=w:[email protected]/* <![CDATA[ */!function(t,e,r,n,c,a,p){try{t=document.currentScript||function(){for(t=document.getElementsByTagName('script'),e=t.length;e--;)if(t[e].getAttribute('data-cfhash'))return t[e]}();if(t&&(c=t.previousSibling)){p=t.parentNode;if(a=c.getAttribute('data-cfemail')){for(e='',r='0x'+a.substr(0,2)|0,n=2;a.length-n;n+=2)e+='%'+('0'+('0x'+a.substr(n,2)^r).toString(16)).slice(-2);p.replaceChild(document.createTextNode(decodeURIComponent(e)),c)}p.removeChild(t)}}catch(u){}}()/* ]]> */#r=53",
      expires: "1434184279"
    }

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#recent-locations-module)Recent Locations module

The recent locations module provides the functionality to store locations in an ordered set using a range of storage adapters. Currently, the only storage adapter available is the LocalStorageAdapter that will store the list in the browser's local storage.

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#usage-1)Usage

Create a new instance;

    var recentLocations = new locator.core.RecentLocations();

In order to check the current browser supports this module, use the `isSupported()` method. Browsers that support local storage and JSON are currently supported.

To add a location;

    var location = { id: 1, name: "CF5", placeType: "postcode" };
    recentLocations.add(location);

To get all locations in order;

    recentLocations.all(); // will return an Array

To remove a location

    recentLocations.remove(1234); // specify a location id

To clear all location history

    recentLocations.clear();

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#geolocation-module)Geolocation module

The geolocation module provides a light abstraction around the browsers' Geolocation API. To test if the browser supports the api, use;

    locator.core.geolocation.isSupported

To obtain the users position, use;

    locator.core.geolocation.getCurrentPosition(onSuccess, onError, options)

See the [API docs](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation.getCurrentPosition) for `getCurrentPosition` info on the parameters of the API.

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#requirejs)RequireJS

If RequireJS is available in the page then the component can be safely included via require:

    require(['path/to/module/api'], function(API) {

      var api = new API('live');

    });

## [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#developing)Developing

To start development make sure node is installed and run:

    npm install
    bower install

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#qunit-tests)QUnit Tests

To run the unit tests use:

    grunt test

This start a local test server on localhost:9999 to run the tests against. The tests are relient on the Node connect server as the fixtures are dynamically created due to their random callback.

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#javascript-linting)Javascript Linting

To lint the javascipt files use:

    grunt jshint

This will run jshint with rules defined in the .jshintrc files.

### [<span class="octicon octicon-link"></span>](https://github.com/BBC-Location-Services/locservices-core-js/blob/master/#javascript-codesniffer)Javascript CodeSniffer

To code sniff the javascript files use:

    grunt jscs