# CUAHSI WOF REST API use example with python - download data in waterML2 format
	import requests
	from lxml import etree
	token = "your_personal_token" # <- get registered here: https://whos.geodab.eu/gs-service/whos/registration.html
## get sites
	url = "https://whos.geodab.eu/gs-service/services/essi/token/%s/view/whos-plata/cuahsi_1_1.asmx" % token
	params = {
		"request": "GetSitesByBoxObject",
		"west": -62.71667000000001,
		"east": -62.71667000000001,
		"north": -35.96667,
		"south": -35.96667,
		"IncludeSeries": False
	}
	req = requests.get(url,params=params)
	f = open('sites.xml','w')
	f.write(req.text)
	exml = etree.fromstring(req.text.encode())
	namespaces = exml.nsmap
	namespaces["his"] = "http://www.cuahsi.org/his/1.1/ws/"
	namespaces["wml"] = "http://www.cuahsi.org/waterML/1.1/"
	matches = exml.xpath("./soap:Body/his:GetSitesByBoxObjectResponse/wml:sitesResponse/wml:site/wml:siteInfo/wml:siteCode",namespaces=namespaces)
	siteCodes = [x.text for x in matches]
## get site info
	url = "https://whos.geodab.eu/gs-service/services/essi/token/%s/view/whos-plata/cuahsi_1_1.asmx" % token
	params = {
	"request": "GetSiteInfo",
	"site": siteCodes[0] # "0009BBB009E7F4067B498FC0073C2AA63D064D27"
	}
	req = requests.get(url,params=params)
	text = req.text.replace("&lt;","<")
	f = open('siteInfo.xml','w')
	f.write(text)
	exml = etree.fromstring(text.encode())
	namespaces = exml.nsmap
	namespaces["his"] = "http://www.cuahsi.org/his/1.1/ws/"
	namespaces["wml"] = "http://www.cuahsi.org/waterML/1.1/"
	matches = exml.xpath("./soap:Body/his:GetSiteInfoResponse/his:GetSiteInfoResult/wml:sitesResponse/wml:site/wml:seriesCatalog/wml:series",namespaces=namespaces)
	variables = []
	beginTimes = []
	endTimes = []
	for match in matches:
	variableCode = match.find("./wml:variable/wml:variableCode",namespaces=namespaces).text
	variables.append(variableCode)
	beginTime = match.find("./wml:variableTimeInterval/wml:beginDateTimeUTC",namespaces=namespaces).text
	beginTimes.append(beginTime)
	endTime = match.find("./wml:variableTimeInterval/wml:endDateTimeUTC",namespaces=namespaces).text
	endTimes.append(endTime)
## get values in wml2 format
	url = "https://whos.geodab.eu/gs-service/services/essi/token/%s/view/whos-plata/cuahsi_1_1.asmx" % token
	params = {
		"request": "GetValuesObject",
		"site": siteCodes[0],
		"variable": variables[0],
		"beginTime": beginTimes[0],
		"endTime": endTimes[0],
		"format": "WML2"
	}
	req = requests.get(url,params=params)
	text = req.text.replace("&lt;","<")
	f = open('values.xml','w')
	f.write(text)
	exml = etree.fromstring(text.encode())
	namespaces = exml.nsmap
	matches = exml.xpath("./wml2:observationMember/om:OM_Observation/om:result/wml2:MeasurementTimeseries/wml2:point/wml2:MeasurementTVP",namespaces=namespaces)
	data = []
	for match in matches:
		data.append({
			"time": match.find("./wml2:time",namespaces=namespaces).text,
			"value": match.find("./wml2:value",namespaces=namespaces).text
		})
## convert to data frame
	import pandas as pd
	data = pd.DataFrame(data)
## save as csv
	f = open("values.csv","w")
	f.write(data.to_csv())
