I recently got one of those cheap china IP cameras (labelled `IPQY-1080P` w/ wifi/lan, 1080p, optional sd card storage, USB powered). Like so often, the firmware of the device is rather poor, e.g. the web frontend needs flash to be installed - inacceptable.

Video can be streamed with ffmpeg or vlc:
* `ffplay rtsp://admin:admin@webcam3:554/11`
* `vlc rtsp://admin:admin@webcam3:554/11`

The second video stream is available under `rtsp://admin:admin@webcam3:554/12`.
