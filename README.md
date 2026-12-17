# What is this?
bell-fuzzy-server is a server project i made from junk basically, its from my long un use Asus X401U laptop fitted with 2gb of Ram + Amd E2 Processor.
Because of it's lowly nature, the server can't run most heavy service like llm, media server and other GUI/Graphic heacy task, so my main goal is to build a reliable server that don't have to do most of the work and client side focused.

## Structure (Will expand Later)


 - Headless Debian Server 
	- Docker Compose
		- Samba (smb file sharing)
		- OSL/CouchDb (Obsidian Live Sync)
		- ~~Jellyfin~~ (Deprecated btw, i don't want to talk about it :< i use Kodi now)
		- Navidrome (I use Symphonium for mobile and Feishin for both windows and linux)
		- Grafana
		- Prometheus 
	- TailScale (VPN access outside local network)
