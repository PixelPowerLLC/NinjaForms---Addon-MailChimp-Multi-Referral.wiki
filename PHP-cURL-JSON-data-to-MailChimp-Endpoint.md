I used this [CodexWorld](https://www.codexworld.com/post-receive-json-data-using-php-curl/) post as a reference.

I setup my data post as a separate function because my code posts three individual times. This solution is creating new MailChimp contacts by posting Ninja Forms data to the members endpoint. The $payload is the JSON data from the WordPress Hook function in the functions.php file.

    function postContact($payload)
    {
        // MailChimp URL members endpoint
        // https://{sub domain from your api key}.api.mailchimp.com/3.0/lists/{list_id}/members

        $url = {build your mailchimp member endpoint url from the example above}
        
        $username = 'any text here';
        $password = 'your MailChimp API key here';

        // Create a new cURL resource
        $ch = curl_init();
        
        curl_setopt($ch, CURLOPT_URL, $url);

        curl_setopt($ch, CURLOPT_USERPWD, "$username:$password");
        
        curl_setopt($ch, CURLOPT_HTTPAUTH, CURLAUTH_BASIC);

        // Attach encoded JSON string to the POST fields
        curl_setopt($ch, CURLOPT_POSTFIELDS, $payload);

        // Set the content type to application/json
        curl_setopt($ch, CURLOPT_HTTPHEADER, array('Content-Type:application/json'));

        // Return response instead of outputting
        curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);

        // Execute the POST request
        $result = curl_exec($ch);
        
        // For testing you can use error_log which will write out to the WordPress logs folder. 
        // There will be a WordPress PHP errors log file.
        // error_log(print_r($result, TRUE));
        
        // Close cURL resource
        curl_close($ch);
    }
