# YHVPlaybackMode

Cassette's stub data playback modes described by `YHVPlaybackMode` typedef.  


<a id="playback-chronological"/>

[`YHVChronologicalPlayback`](#playback-chronological)  
Default mode in which next recorded scene will be played only if previous one has been completed.  
With this mode and stubs for multiple requests located on tape, next stub component will be played only after previous confirmed stub receive. This mode is natural direction in which requests will complete at same moment as they completed when has been recorded.  

<a id="playback-momentary"/>

[`YHVMomentaryPlayback`](#playback-momentary)  
Mode in which recorded scenes played in same order as they has been recorded, but complete right after they has been sent.  
With this mode and stubs for multiple requests located on tape, next stub component will be played only after all stub components for previous request has been played.