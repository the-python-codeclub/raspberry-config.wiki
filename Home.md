# Headless WiFi setup
Schrijf een leeg bestand met de naam ssh naar de root van de sd-kaart
Kopieer onderstaande code en schrijf deze weg als `wpa_supplicant.conf` naar de root van sd  

_ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev_  
_update_config=1_  
_country=US_  

_network={_  
_  ssid="Bot-net"_  
_}_  

# updaten van de Raspberry PI firmware 
sudo rpi-update  

# Gebruikers toevoegen

sudo adduser $GEBRUIKER gpio
sudo usermod -a -G gpio $GEBRUIKER
