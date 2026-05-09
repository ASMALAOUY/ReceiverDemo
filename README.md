# ReceiverDemo

Application Android démontrant l'utilisation des **BroadcastReceiver** en Java.

## Fonctionnalités

- **Receiver dynamique** — détecte les changements du mode avion (`ACTION_AIRPLANE_MODE_CHANGED`)
- **Receiver statique** — s'exécute au démarrage du téléphone (`BOOT_COMPLETED`)
- **Broadcast custom** — envoi et réception d'un événement interne depuis l'Activity

## Stack

- Java · Android SDK · API 24+

## Structure

```
app/src/main/java/com/example/receiverdemo/
├── MainActivity.java
├── AirplaneModeReceiver.java   # Dynamique
├── BootReceiver.java           # Statique
└── CustomEventReceiver.java    # Custom intra-app
```

## demo 

https://github.com/user-attachments/assets/73bb9515-e832-44b6-ab2e-65106840e195


| Bouton "Activer Receiver Avion" puis toggle mode avion | Toast affiché |
| Bouton "Envoyer Custom Broadcast" | Toast "Custom reçu" |
| `adb reboot` sur émulateur | Toast "Téléphone démarré" |
