        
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
