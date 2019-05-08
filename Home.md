Welcome to the lmadsapi wiki!

# LMADS API integration guide
## Getting Started
Getting started with the lmadsapi is very simple. The following section will let you quickly start using the lemma ads platform. 

Integration can be done in three phases:
* **Integration Phase:** Use our test end point to try our ad samples and make changes in you system so that you can parse our responses and render them in your end user device; After this phase you system is ready for making calls to our platform and able to parse our responses

* **Test Phase:** Use our live end point to start with limited ad requests and match the numbers
In this phase we will focus on if both the systems are able to track the ads being displayed on end user devices 

* **Live Phase:** If the above phase passes then we are good to go live with the agreed SLA and traffic
___

### 1. Integration
**Test Endpoint: http://testads.lemmamedia.com/lmads?**

Example GET URL to make ads request to our platform: http://testads.lemmamedia.com/lmads?pid=1&aid=1010&at=3

Where the query parameters pid, aid are generated while you register an adunit in our platform

* `pid` :the partner identifier unique to each partner
* `aid` :the specific adtag in case of RTB display / mobile requests. 
     In case of outdoor screen it represent the specific screen

#### List of API paramters
**Mandatory**

| Name          | Type    | Description                  | Default Value  |
|---------------|---------|------------------------------|----------------|
| `pid`         | Integer | Partner Identifier           |  |
| `aid`         | Integer | Screen Identifier or adtag   |  | 
| `at`          | Integer | Ad Type banner/video/Richmedia| |
| `rtb`         | Integer | Is RTB demand requested       | |
| `ip`          | String  | End device IP ||
| `dlat`,`dlon` | Double  | device location parameters latitude and longitude | |


**Recommended**

| Name          | Type    | Description                  | Default Value  |
|---------------|---------|------------------------------|----------------|
| `ifa` / `dpidsha`/ `dpidmd` | String| Any or all of Device Identifiers|  |
| `osv`         | String  | OS Version                   | |
| `vh`          | Integer | video height                 | |
| `vw`          | Integer | video width                  | |


**Optional**

| Name          | Type    | Description                  | Default Value  |
|---------------|---------|------------------------------|----------------|
| `iploc`       | String| comma separated lat,lon        |  |
