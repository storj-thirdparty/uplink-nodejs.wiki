## Flow Diagram

![](https://github.com/storj-thirdparty/uplink-nodejs/blob/master/README.assets/arch.drawio.png)



## Binding Functions

#### parse_access(String)
	* function parse_access to parses serialized access grant string
	* pre-requisites: None
	* inputs: Serialized Access (String)
	* output: AccessResult (Object)

#### request_access_with_passphrase(String, String, String)
	* function request_access_with_passphrase requests satellite for a new access grant using a passhprase
	* pre-requisites: None
	* inputs: Satellite Address (String), API key (String), Passphrase (String)
	* output: AccessResult (Object)

#### config_request_access_with_passphrase(Object, String, String, String)
	* function config_request_access_with_passphrase requests satellite for a new access grant using a passhprase and config
	* pre-requisites: None
	* inputs: Config (Object), Satellite Address (String), API key (String), Passphrase (String)
	* output: AccessResult (Object)

#### open_project(Object)
	* function open_project opens project using access grant
	* pre-requisites: request_access_with_passphrase or config_request_access_with_passphrase
	* inputs: Access (Object)
	* output: ProjectResult (Object)

#### config_open_project(Object, Object)
	* function open_project opens project using access grant and config
	* pre-requisites: request_access_with_passphrase or config_open_project
	* inputs: Config (Object), Access (Object)
	* output: ProjectResult (Object)