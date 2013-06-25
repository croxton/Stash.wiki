The Mustash API allows you to trigger predefined cache breaking rules via a URL endpoint.

1. On the settings screen, create one or more API hooks, and enter an API key. Make a note of the API URL displayed on the settings screen

2. Create one or more cache-breaking rules for the hook(s) that you just created.

3. To trigger rules attached to your custom hook, pass the hook as an argument to the API URL
    
          http://www.my_website.com/?ACT=123&key=123&hook=my_hook

