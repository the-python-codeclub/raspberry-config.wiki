# updaten van de Raspberry PI firmware 
sudo rpi-update  

# Gebruikers toevoegen

sudo adduser $GEBRUIKER gpio
sudo usermod -a -G gpio $GEBRUIKER
