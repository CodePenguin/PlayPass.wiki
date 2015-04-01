# Example Passes
The following are examples of passes that you could add to your config file for various services:

#### Amazon Instant Video Watchlist

```
<pass enabled="1" description="Amazon Instant Video Watchlist">
	<scan name="Amazon Instant Video" />
	<scan name="Prime Watchlist" />
	<scan name="TV Shows" />
	<scan name="*" />
	<queue name="*" />
</pass>
```

#### Hulu Queue
```
<pass enabled="1" description="Hulu Queue">
	<scan name="Hulu" />
	<scan name="Your Queue" />
	<scan name="Sort By Date" />
	<queue name="*" />
</pass>
```