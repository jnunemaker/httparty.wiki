## Certificate Verification is Failing

You'll need to configure where your certificates live since OpenSSL cannot find one to validate the authenticity. This can be done by grabbing the certificates from [the curl website](http://curl.haxx.se/ca/cacert.pem). You'll want to save the file somewhere reliable, such as the root of RailsInstaller (i.e. C:\RailsInstaller\cacert.pem). Also be sure that the file extension is `.pem` and not `.pem.txt`.

Now you'll need to set up your environment so that OpenSSL knows about the certificates and verifies SSL requests against them. To edit your environment variables navigate to `Control Panel > System and Security > System`. In the side bar click on `Advanced system settings` which will open a window titled `System Properties`. Click on the `Environment Variables` button to bring up another window.

Click on the `New...` button in the `System Variables` section. Here you will want to fill in the following information:

**Variable Name:** `SSL_CERT_FILE`

**Variable Value:** The location of `cacert.pem` (i.e. C:\RailsInstaller\cacert.pem)

Click `OK`

Now launch a ruby repl to see if everything is working:

```ruby
require 'httparty'
puts "HTTParty Version: #{HTTParty::Version}"
response = HTTParty.get('https://google.com')
puts "Response Length: #{response.length}"
```

If an exception gets raised, it means that OpenSSL is still misconfigured. If the script exits cleanly, then you are now validating SSL certificates! Congrats!