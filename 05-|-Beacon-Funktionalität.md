# Ursprünglicher Plan
Expo-Guide wurde mit der Verwendung von **[Estimote Proximity Beacons](https://estimote.com/#proximity)** geplant. Für jedes Exponat sollte eine Beacon in der Ausstellung angebracht werden. Dadurch sollte dem Nutzer der Besuch der Ausstellung vereinfacht werden und den Zugriff auf weitere Informationen ermöglichen.
Durch die Implementation der Estimote Beacons soll die Interaktion automatisiert werden, indem Exponate in der nahen Umgebung automatisch in den Fokus der App gerückt werden.
***

# Problematik
Expo-Guide wurde mit React-Native entwickelt, da es die Entwicklung nativer Apps sowohl für Android als auch IOS erleichtert. Des weiteren bietet Estimote einen Reach-Native-Wrapper für die Funktionalität der Estimote Proximity Beacons auf **[Github](https://github.com/Estimote/react-native-proximity)** anbietet.
Leider waren wir durch Kompatibilitätsprobleme nicht in der Lage, die Beacons in die React-Native-App zu implementieren.