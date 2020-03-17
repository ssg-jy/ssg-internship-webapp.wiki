        
        /*
         * type POST이면 contentType은 "application/x-www-form-urlencoded;"
         * type GET이면 contentType은 "application/json; charset=UTF-8"
         */
        jQuery.ajax({
			type 		: "POST",
			url 		: logUrl,
			data 		: params,
			dataType 	: "json",
			contentType : "application/x-www-form-urlencoded;",//"application/json; charset=UTF-8", - get
			success 	: function(data) {
				alert("success "+data);
			},
			error 		: function(request, response, error) {
				alert("ajax error: "+request.status+" "+error);
			}
		});

    /**
     * 에러로그 받음
     */
    @RequestMapping(value="/errorLog")
    @ResponseBody
    public String errorLog(@RequestParam Map<String, String> log) {
		
    	errorMonitorService.sampleTestCount(log.get("url"), log.get("exceptionMsg"));
    	
    	String s = "conroller changed22\n";
    	for( Map.Entry<String, String> elem : log.entrySet() ){
            s += String.format("키 : %s, 값 : %s\n", elem.getKey(), elem.getValue());
        }
    	return s;
    }
    
    @RequestMapping(value="/errorLog", method = RequestMethod.POST)
    @ResponseBody
    public String errorLogPost(@RequestParam Map<String, String> log) {
    	/*
            , @RequestParam String exceptionMsg
            , @RequestParam String exceptionCode
            , @RequestParam String url
            , @RequestParam String line
            , @RequestParam String column
            , @RequestParam String errorObject*/
    	errorMonitorService.sampleTestCount(log.get("url"), log.get("exceptionMsg"));
    	
    	String s = "POST Received\n";
    	for( Map.Entry<String, String> elem : log.entrySet() ){
            s += String.format("키 : %s, 값 : %s\n", elem.getKey(), elem.getValue());
        }
    	return s;
    }