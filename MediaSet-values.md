## This is not an exhaustive list
### As of 04/12/2015, updated 14/04/2016
<pre>
android-download-high
android-mainprofile-phone
android-mainprofile-tablet
android-phone-rtmp-high
android-phone-rtmp-low
android-phone-tablet-rtmp-3g
android-tablet-rtmp
apple-ios-download-high
apple-ipad-hls
apple-iphone4-hls
apple-iphone4-ipad-hls-3g
audio-syndication
audio-syndication-dash
audio-syndication-high
audio-syndication-low
audio-syndication-med
audio-syndication-vlow
bt-cardinal
emp
flash-iplayer-all
flash-iplayer-all-ns
flash-iplayer-sd
flash-iplayer-sd-ns
freesat
iptv-all
iptv-sd
journalism-flash-3g
journalism-flash-mobile
journalism-flash-tablet
journalism-http-3g
journalism-http-mobile
journalism-http-tablet
journalism-pc
legacy-iptv-all
legacy-iptv-sd
mobile-cellular-baseline
mobile-cellular-main
mobile-phone-baseline
mobile-phone-main
mobile-tablet-baseline
mobile-tablet-main
ms-legacy
partner
pc
pc-bigscreen
pc-sd
ps3
stb-all-h264
stb-sd-all-h264
stb-sd-med-h264
stb-sd-all-h264-abr
</pre>

````javascript
				flash : {
					desktop : "pc",
					cellular : "mobile-cellular-baseline",
					mobile : "mobile-phone-baseline",
					tablet : "mobile-tablet-baseline"
				},
				html5 : {
					desktop : "apple-ipad-hls",
					cellular : "apple-iphone4-ipad-hls-3g",
					mobile : "apple-iphone4-hls",
					tablet : "apple-ipad-hls"
				},
				j2 : {
					desktop : "pc",
					cellular : "mobile-cellular-main",
					mobile : "mobile-phone-main",
					tablet : "mobile-tablet-main"
				}
			},
			journalism : {
				flash : {
					desktop : "journalism-pc",
					cellular : "journalism-flash-3g",
					mobile : "journalism-flash-3g",
					tablet : "journalism-flash-3g"
				},
				html5 : {
					desktop : "journalism-http-tablet",
					cellular : "journalism-http-3g",
					mobile : "journalism-http-mobile",
					tablet : "journalism-http-tablet"
				},
				j2 : {
					desktop : "journalism-http-tablet",
					cellular : "journalism-http-3g",
					mobile : "journalism-http-mobile",
					tablet : "journalism-http-tablet"
				}
````