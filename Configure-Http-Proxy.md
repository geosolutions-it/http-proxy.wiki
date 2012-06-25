As just said before in the Home page of this Wiki, the Http Proxy is a component used in order to provide a mechanism that controls all incoming client's requests. This proxy must be configured with desidered policies. For this reason, in the `src/main/resources` folder there is a particular file named `proxy.properties` that rapresents the current configuration of the Proxy. The file is shown below:


	# ##################
	# CONNECTION MANAGER
	# ##################
	timeout = 30000
	connection_timeout = 30000
	max_total_connections = 60
	default_max_connections_per_host = 6	
	
	# #################
	# Stream Byte Size
	# #################
	defaultStreamByteSize=1024
	
	# ###########
	# WHITE LISTS
	# ###########
	hostnameWhitelist = localhost,demo1.geo-solutions.it,demo.geo-solutions.it,sr-vm107-		sitgs1,datigis.comune.fi.it,tms.comune.fi.it
	
	mimetypeWhitelist = application/force-	download,text/html,text/plain,application/xml,text/xml,application/vnd.ogc.sld+xml,application/vnd.ogc.gml,application/json	,application/vnd.ogc.wms_xml,application/x-www-form-urlencoded
	
	methodsWhitelist = GET,POST,PUT
	
	#hostsWhitelist = 127.0.0.1
	
	#reqtypeWhitelist.capabilities = (([&]?([Rr][Ee][Qq][Uu][Ee][Ss][Tt]=[Gg]et[Cc]apabilities))|([&]?	(version=1\\.1\\.1)))+
	reqtypeWhitelist.capabilities = .*[Gg]et[Cc]apabilities.*
	reqtypeWhitelist.featureinfo = .*[Gg]et[Ff]eature[Ii]nfo.*
	reqtypeWhitelist.csw = .*csw.*
	reqtypeWhitelist.geostore = .*geostore.*
	reqtypeWhitelist.fdh = (.*exist.*)|(.*xmlJsonTranslate.*)|(.*pdf.*)|(.*map.*)|(.*d.*)

You can easily see that there are some sub-sections into the file. The first provide some properties for the connection manager like timeout time, connection timeout time, max total connections allowed and the max number of connection per host.
The second sub-section provides a parameter that rapresent the default stream byte size.
The third sub-section is the section where are specified all white lists containing allowed host names, mime types, methods, and various kind of requests. Editing this file in an appropriate way is possible to specify the desidered policy.