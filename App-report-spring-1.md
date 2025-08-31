The app we have chosen, is called VLC for Android, VLC for Android is the official open-source port of the VLC media player for Android, Android TV, and ChromeOS. Its main features include: 

 

Playback of almost any audio or video file format ( MP4, AVI, MOV, etc.) 

Streaming support  

Network shares support  

Support for subtitles, Teletext, Closed Captions 

Media library to browse and manage music and video 

Audio equalizer, filters, and playlist management 

Gesture controls for brightness, volume, and seeking 

Chromecast and multi-track/subtitle support 

The app could be completely free, open-source, and ad-free. It does not collect user data and is developed by volunteers under the GPLv2+ license. Its sustainability comes mainly from community support and donations rather than ads or in-app purchases. The app has around 100M+ downloads. It has some interesting aspects such as; Versatility: it plays virtually all media formats without requiring extra codecs. Completely free & open source: no ads, no tracking, no hidden fees. Community-driven development: maintained by volunteers globally, not by a commercial vendor. Massive adoption: billions of total downloads with no traditional marketing campaign. 

 

The app was develop using Kotlin and java for the Android app, C/C++ for LibVLC native engine and shell for some build scripts. The repo has around 690 forks, in terms of commits the exact numbers aren’t available, but given the long development history, the repository is large (tens of thousands of commits). 

 

The main componentes of the application are : 

application/: Android app code (UI, activities, Kotlin/Java). 

libvlc/: Android Gradle module embedding the VLC core (C/C++), exposes APIs through JNI. Can also be used as a standalone SDK. 

medialibrary/: AAR module for media indexing and metadata management  

buildsystem/compile.sh: Scripts to build LibVLC and medialibrary from source for different ABIs. 

 

In terms of contribution, development happens mainly on VideoLAN’s GitLab, with GitHub acting as a mirror. Issues and merge requests are tracked on GitLab. When using branches; the repo uses a master/main branch and release branches. Lastly the project is driven by volunteers, with more than 170 contributors over its history. 

 

 

Business questions  

Question 1 (Type 2): Which subtitle formats/sources (SRT, ASS, embedded) lead to the most manual offset adjustments, and for which content types does this happen most often? 

Possible data sources: 

On-device playback telemetry: subtitle_loaded, subtitle_offset_changed, content_duration,  with source (file, SMB, HTTP). 

Subtitle load times and parse errors (logs). 

 

How it’s displayed in the app (UX): 

In the player overlay, show a suggested chip (based on last offset used for that video/series/source). 

In the Subtitles panel, an option “Remember offset by source” and an indicator of the last applied offset for the subtitles. 

A button that active “CC to auto-adjust.” 

 

Question 2 (Type 2): Which search queries fail (no results or instant bounce), and which filters (media type, folder, duration) would help users find items faster? 

Possible data sources: 

Local events such as: search_opened, query_submitted, results_count, result_clicked, time_to_click, back_without_click. 

Metadata such as: title, artist, duration, folder, tags. 

 

How it’s displayed in the app (UX): 

Search screen with space for filters such as: Videos/Music, >20 min, Current folder, With subtitles. 

Real time suggestions with match highlighting. 

Gentle empty state banner with a suggestion such as: “Filter by current folder?” with an apply button. 

 

Question 3 (Type 4): Which device + Android version + HW/SW (Hardware decoding/ software decoding) mode combinations correlate with rebuffering, crashes, or high battery drain? 

Possible data sources: 

Anonymous metrics: time_to_first_frame, rebuffer_count/duration, decoder_used (HW/SW). 

Operative system:frame rate, temperature/battery, battery level. 

Error logs, crash reports (bucketed by device fingerprint). 

       c) How it benefits the app/business: 

Auto setting HW vs SW, tune buffer sizes, disable problematic codecs. 

Fewer rebuffers/crashes, which means higher Play Store ratings, better retention, stronger project reputation, and more adoption/donations. 

Auto compatibility guidance for the users 

 

 

 

 

 

 

 

 

 

 

 