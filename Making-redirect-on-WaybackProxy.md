> [!NOTE]
> Simulated login will not work while accessing from WaybackProxy (because of POST is not implemented on WaybackProxy)

## Add the code
Below of:
```py
elif GEOCITIES_FIX and hostname == 'www.geocities.com':
				# Apply GEOCITIES_FIX and pass it through.
				_print('[>]', archived_url)

				split = archived_url.split('/')
				hostname = split[2] = 'www.oocities.org'
				request_url = '/'.join(split)
```
Add this code (Replace [YOUR GS2009 IP] with your gs2009 instance ip):
```py
elif hostname in ('google.com', 'google.co.jp', 'www.google.com', 'www.google.co.jp'):
				_print('[>]', archived_url)

				split = archived_url.split('/')
				hostname = split[2] = '[YOUR GS2009 IP:PORT]'
				request_url = '/'.join(split)
```

Below of this code:
```py
if GEOCITIES_FIX and hostname in ('www.oocities.org', 'www.oocities.com'):
			mode = 1 # oocities
```
Add this code:
```py
elif hostname in ('google.com', 'google.co.jp', 'www.google.com', 'www.google.co.jp'):
			mode = 2 # for google redirect
```

Save it then should work (i forgot)