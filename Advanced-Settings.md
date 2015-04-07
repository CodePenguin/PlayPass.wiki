### Configuration File
PlayPass uses XML configuration files for all its settings. The following is an example of a config file.

```
<playpass>
	<settings>
	</settings>
	<passes>
		<pass enabled="1" description="Hulu Queue">
			<scan name="Hulu">
				<scan name="Your Queue">
					<scan name="Sort By Date">
						<queue name="*" />
					</scan>
				</scan>
			</scan>
		</pass>
	</passes>
</playpass>
````

The `settings` section can have multiple nodes added to support advanced configurations.  The following sections describe what settings are available.  You can leave out any settings and the default values will be used.

#### Connecting to PlayOn/PlayLater
If your PlayOn server is running on a different port than the default (configured in the PlayOn settings) or is on a different machine than you are running PlayPass, add the following section to your config and modify the `host` and `port` settings to match your configuration:
```
<playon host="HOSTNAME" port="9999" />
```

#### Limits
PlayPass currently supports two types of limiters when queueing files.  The first is `queue_duration` which sets a maximum total duration of the videos to queue for the current run.  The second is `queue_count` which sets a maximum amount of videos to queue for the current run.  You can add the following section to your config file and tweak as needed:
```
<limits queue_duration="2:00:00" queue_count="3" />
```
The above example will queue up 3 videos or 2 hours worth total of video.  You can just add one of the limits or both depending on your needs.

#### Logging
To log to a text file add the following XML to your `settings` node in your configuration file.

```
<loggers>
	<logger enabled="1" verbose="1" settings="Provider=TextFileLogger;Filename=PlayPass.log;Append=1" />
</loggers>
```

If you want it to store the file somewhere else, change the "Filename=" text above to include the full path to the filename you'd like to use.  

If you want the file to only include the log messages for the last time PlayPass was executed, change the value of `Append` to `0`.

Change the `verbose` setting on the `logger` to `1` if you want to include verbose messages for debugging, otherwise change it to `0`.

#### Queue Lists and skip files
PlayPass uses a Queue List to keep track of previously queued items.  The default Queue List provider is called `FileQueueList` and stores a special `MEDIA_TITLE.playpass.skip` file in the default recording location for PlayLater.  If you don't want a bunch of skip files cluttering up your PlayLater folder, add the following section to your `settings` node and change the "Data Source" to point to a folder that the skip files will be written to.

```
<queuelist settings="Provider=FileQueueList;Data Source=c:\temp" />
```