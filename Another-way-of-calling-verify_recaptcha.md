Just FYI. I had trouble getting the plugin to work directly with the constants RECAPTCHA_PUBLIC_KEY and RECAPTCHA_PRIVATE_KEY that were in my environment.rb file (maybe because I was on windows?). So had to write my verify_captcha call like this

<pre>
<code>
     if request.post? and not verify_recaptcha(:private_key => RECAPTCHA_PRIVATE_KEY)
		flash[:error] = "The words do not match the ones in the recaptcha image!"
		return
     end
</code>
</pre>

Also had to do the same with the recaptcha_tags call
<pre>
<code>
      <%= recaptcha_tags(:public_key => RECAPTCHA_PUBLIC_KEY) %>
</code>
</pre>