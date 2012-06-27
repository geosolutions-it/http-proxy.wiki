As just said before in the Home page of this Wiki, the Http-Proxy is a component used in order to provide a mechanism that controls all incoming client's requests. This proxy must be configured with desidered policies. For this reason, there is a particular file named `proxy.properties` that rapresents the current configuration of the Proxy. There are some sub-sections into the file.:


    # ##################
    # CONNECTION MANAGER
    # ##################
    timeout = 30000
    connection_timeout = 30000
    max_total_connections = 60
    default_max_connections_per_host = 6

In the previous section, you can see a list of some properties for the connection manager:
* **timeout** defines the socket timeout for waiting for a new data; or, put differently, represents the maximum inactivity period between two consecutive data packets.
* **connection_timeout** determines the timeout until a connection is established.
* **max_total_connections** represent the maximum number of total connections available.
* **default_max_connection_per_host** represent the maximum number of total connections available per host.

		# #################
		# Stream Byte Size
		# #################
		defaultStreamByteSize=1024

In this section there is only a parameter: **defaultStreamByteSize**. It simply represents the default size of the stream.
	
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

The last section includes all white lists containing allowed request's parameters:
* **hostnameWhitelist** includes all host names allowed for this proxy
* **mimetypeWhitelist** includes all content types allowed for this proxy
* **methodsWhitelist** includes all HTTP methods allowed for this proxy
* **reqtypeWhitelists parameters** are lists of regular expressions that provide the correct format for each specific allowed request.

It's important to point out that if you want to add new rules in the configuration, you must edit this file.
For example, if you like to add a new generic request for non standard services requests, you must add it with a regular expression in the **reqtypeWhitelist.fdh** field.

**If you want that the prooxy doesn't consider a particular whitelist in the configuration file, you must be sure that this whitelist doesn't contain any regular expression or, alternatively, you have to comment the line with the "#" character in this way:**

    #hostsWhitelist = 127.0.0.1

**Doing this, for example, the "hostWhitelist" will be ignored by the proxy during the configuration**