The configuration you have seen time and time again, bombarded with loads of comments. Using Notepad++, its much more relaxing to view!

```yaml
# This is the configuration file for stability!
# If you dont know what an option is, dont change it drastically!

# Mainly used for finding issues, dont touch the schema!
plugin:
  # Should stability output extra messages to the console?
  verbose: false
  # Its best you never touch this value!
  schema: 1.5
# Here is where all the magic happens. In here, you can
# customize almost everything stability does.
algorithm:
  # This is the modifier of how long stability will distance
  # The time between a latency measurment. The bigger, the smoother
  # The tps value will be. Keep this below 200 for accuracy.
  tps-padding: 175
  # The Sample count determines how long the old samples should
  # stay in the memory, for use of finding out a future issue.
  # This is actually added to 128 (for the map) Keep this below 128
  sample-count: 8
  # Here is where most of the thresholds and limits are defined.
  threshold:
    # This determines what server lag is. Typically 17.5 is when
    # people start to notice, however, if the server is commonly at
    # 17.5, or lower, it is best to set it even lower to create accuracy
    # contrast for stability to detect.
    ticks-per-second: 17.5
    # This determines when the memory is low via percentage. Mainly,
    # 33 percent of any server size ram is low. Change this accordingly.
    # Keep this below 80% Remember. this is the LOW RAM threshold!
    memory-percent: 33
    # Chunks are handled in here
    chunk:
      # When chunks can be unloaded, we dont want to do it all at once.
      # That will in some cases cause lag spikes over 5 seconds span!
      # This value determines the speed of unloading chunks.
      # Unless you have over 60,000 chunks loaded at a time, keep this.
      max-unloads-per-tick: 75
      # This value determines when there is chunk overload. Meaning,
      # Chunks being loaded at one instance. If you are a big server,
      # You may want to increase this depending on players.
      overload-threshold: 256
      # Garbage collection is like the last-stand-emergency for stability.
      # If the ram gets down to (default 128 mb), stability will call GC
      # GC clears the ram of unused objects. THIS WILL CAUSE A LAG SPIKE
      # However IT MAY PREVENT YOUR SERVER FROM CRASHING!
      garbage-collection-ram: 128
    # Redstone got it's own section. Configure for redstone here
    redstone:
      # This is the max redstone updates per "redstone tick".
      # For perspective, to get this value to 64, you would need a lot of
      # redstone clocks. 
      max-updates-per-rtick: 64
      # Redstone is never broken automatically. It is only called when
      # Someone uses /st act breakclocks. Prevent this if you dont want that.
      # Note: This will only break FAST-CLOCKS. Not slow ones.
      action-break-clocks: true
    # Here, you can define mob-culling. Culling simply gets rid of the excess.
    cull:
      # Adaptive culling wont always follow the threshold. It will only cull
      # To this limit if the server is "lagging" defined above. 
      adaptive:
        # Disable this to prevent adaptive culling.
        enable: true
        # If more than this ammount of mobs are in a single chunk, stability will
        # Keep removing mobs until it gets below or at the cull limit.
        mobs-per-chunk: 35
        # Cull hostile mobs to a different limit here (0 defaults to the mobs-per-tick)
        mobs-hostile-per-chunk: 0
        # Cull peaceful mobs to a different limit here (0 defaults to the mobs-per-tick)
        mobs-peaceful-per-chunk: 0
      # Active culling ALWAYS follows this. Meaning, no one chunk can ever have more than
      # This cull limit. The active culler is good for creative players deciding to fill
      # an entire plot with villagers. 
      active:
        # Disable this to allow the villagers (thousands of them) to rule.
        enable: true
        # This is the cull limit. This should always be higher then the adaptive cull limit.
        # You should also keep in mind the size of chunks, related to your cull limit.
        # Keep this value above 25 (which is low). RECOMMENDED: 64
        mobs-per-chunk: 100
        # Cull hostile mobs to a different limit here (0 defaults to the mobs-per-tick)
        mobs-hostile-per-chunk: 0
        # Cull peaceful mobs to a different limit here (0 defaults to the mobs-per-tick)
        mobs-peaceful-per-chunk: 0
      # Other mob-culling stuff
      other:
        # Should we cull the puppies, kitties, and loyal horses?
        cull-tamable: false
  # Enable or disable extras here
  feature:
    # The map graph is a map-render of the current (and older) server stats.
    # The map has a custom enchantment in it which prevents it from being sold
    # And, the map is not able to be dropped, also denying you to use any chest
    # Or inventory while monitoring. Disable this to not use the map.
    map-graph: true
    # Settings for the dispatcher
    dispatcher:
      # Change the update speed of when to dispatch stats to monitors
      display-ticks: 5
      # Should the dispatcher slow down even further when many players are monitoring
      dispatcher-suppression:
        # The amount to trigger stability to suppress dispatching.
        monitor-threshold: 6
        # Set the dispatch speed if the threshold above is met
        # In this case if more than 6 players are monitoring, set the update speed to 1 per sec
        display-ticks: 20
    # The stack trace tracer tracks all plugins events and determines its impact
    # This can cause a decent amount of lag, it is recommended you keep the max trace limit.
    stack-trace-tracer:
      # Disable this if you dont use it, so others cant use it either.
      enable: true
      # Set the maximum time a player can trace all plugins. (30 seconds is 600 ticks)
      max-tick-trace: 600
```

Generated, the config looks like this

```yaml
# This is the configuration file for stability!
# If you dont know what an option is, dont change it drastically!

plugin:
  verbose: false
  schema: 1.5.3
algorithm:
  tps-padding: 175
  sample-count: 8
  threshold:
    ticks-per-second: 17.5
    memory-percent: 33.0
    chunk:
      max-unloads-per-tick: 100
      overload-threshold: 256
      garbage-collection-ram: 128
    redstone:
      max-updates-per-rtick: 64
      action-break-clocks: true
    cull:
      adaptive:
        enable: true
        mobs-per-chunk: 35
        mobs-hostile-per-chunk: 0
        mobs-peaceful-per-chunk: 0
      active:
        enable: true
        mobs-per-chunk: 100
        mobs-hostile-per-chunk: 0
        mobs-peaceful-per-chunk: 0
      other:
        cull-tamable: false
  feature:
    map-graph: true
    dispatcher:
      display-ticks: 5
      dispatcher-suppression:
        monitor-threshold: 6
        display-ticks: 20
    stack-trace-tracer:
      enable: true
      max-tick-trace: 600
```