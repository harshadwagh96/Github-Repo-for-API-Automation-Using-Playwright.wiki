- Note:
  - We are using the **## "request" **. 
  - then open the newcontext() with the request.

- Now firstly use the API method. (GET,POST,PUT,PATCH, etc...)
  - use the newcontext variable.Method()
   
- ex: 
  const{test, request} = require('@playwright/test');
  
  ---create a test case---
  test('Login API test case', async()=>   //when we perform the API testing, the async parameter is kept blank, doesn't define the "browser", "page". 
  {
       const req = await request.newcontext();  // open the new context
       
       const resquestPayload = req.post('url',
       {data:                     //use the API method and add the API URL and Payload in the ().
        })
       except (resPayload.ok()).tobetruthy();  //assertion on the success reponse code

       const loginresponseJson = resPayload.json();   //check the body response data in the json and create a variable and store the response data in json
       const jsonResponse = loginresponseJson.token;   //capture or grab the specific parameter response from JSON.

 });
  