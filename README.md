LAB 16 – MAÎTRISER LES SERVICES DANS UNE APPLICATION ANDROID

Cours : Programmation Mobile – Android avec Java


OBJECTIFS DU LABORATOIRE

Créer une application Chronomètre Service entièrement en Java qui utilise :

- Un Foreground Service (obligatoire depuis Android 8.0)
- Une notification persistante qui affiche le temps en direct
- Un Bound Service pour communiquer avec l’Activity
- Démarrage et arrêt depuis l’interface utilisateur

À la fin, vous comprendrez le cycle de vie des Services, onStartCommand, onBind, START_STICKY, les restrictions Android et les bonnes pratiques.


PRÉ-REQUIS

- Android Studio installé.
- API minimale 24 (Android 7.0).
- Connaissances de base en Java (classes, threads, handlers).


ÉTAPE 1 – CRÉER LE PROJET (3 minutes)

1. Ouvrir Android Studio.
2. File → New → New Project → Empty Activity.
3. Nom du projet : ServiceChronometreJava
4. Langage : Java
5. Minimum SDK : API 24
6. Finish.


ÉTAPE 2 – CRÉER LA CLASSE DU SERVICE (15 minutes)

Créer une classe ChronometreService qui étend Service.

Implémenter les méthodes :

- onCreate() : initialiser le chronomètre (temps écoulé = 0) et préparer le canal de notification (Android 8+).
- onStartCommand(Intent, int, int) : démarrer un thread ou Handler pour incrémenter le temps chaque seconde. Retourner START_STICKY pour que le service redémarre automatiquement si le système le tue.
- onBind(Intent) : retourner un IBinder (classe interne Binder) pour que l’Activity puisse appeler des méthodes comme getCurrentTime() ou resetTime().
- onDestroy() : arrêter le thread/handler, supprimer la notification.

Points importants :

- Utiliser Handler avec postDelayed ou un thread séparé pour ne pas bloquer le thread principal.
- La notification doit être permanente et afficher le temps sous forme mm:ss ou HH:mm:ss.
- Construire la notification avec NotificationCompat.Builder et appeler startForeground(notifId, notification).


ÉTAPE 3 – DÉCLARER LE SERVICE DANS LE MANIFEST (2 minutes)

Ouvrir AndroidManifest.xml. Ajouter la déclaration du service dans la balise <application> :

<service android:name=".ChronometreService"
         android:enabled="true"
         android:exported="false" />

L’attribut exported="false" signifie qu’aucune autre application ne peut utiliser ce service.


ÉTAPE 4 – PERMISSION POUR LES NOTIFICATIONS (1 minute)

Dans AndroidManifest.xml, avant la balise <application>, ajouter la permission pour les notifications (obligatoire à partir d’Android 13) :

<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />

Pour Android 13+ (API 33+), il faudra demander cette permission dynamiquement dans l’Activity.


ÉTAPE 5 – CRÉER L’ACTIVITY (12 minutes)

Créer MainActivity.java (l’Activity principale). Elle doit :

- Déclarer un ServiceConnection pour se lier au ChronometreService.
- Stocker une référence du Binder pour appeler les méthodes du service (getCurrentTime, reset).
- Avoir des boutons Démarrer, Arrêter, Réinitialiser.
- Gérer les permissions de notification pour Android 13+.
- Dans onCreate, lancer le service avec startService() (le rend foreground) et se lier avec bindService().

Structure du ServiceConnection :

private ServiceConnection connection = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        ChronometreService.LocalBinder binder = (ChronometreService.LocalBinder) service;
        chronoService = binder.getService();
        isBound = true;
    }
    @Override
    public void onServiceDisconnected(ComponentName name) {
        isBound = false;
    }
};

Démarrer le service au lancement de l’Activity :

Intent serviceIntent = new Intent(this, ChronometreService.class);
startService(serviceIntent);
bindService(serviceIntent, connection, Context.BIND_AUTO_CREATE);

Arrêter le service et se délier dans onDestroy :

if (isBound) unbindService(connection);
stopService(new Intent(this, ChronometreService.class));


ÉTAPE 6 – LE LAYOUT (2 minutes)

Fichier res/layout/activity_main.xml. Utiliser un LinearLayout vertical avec :

- Un TextView pour afficher le temps (id = timeTextView, texte "00:00:00").
- Un bouton "Démarrer" (id = startButton).
- Un bouton "Arrêter" (id = stopButton).
- Un bouton "Réinitialiser" (id = resetButton).

Centrer les éléments et ajouter un padding.


ÉTAPE 7 – LANCER ET TESTER (5 minutes)

1. Compiler et exécuter l’application sur un émulateur API 24+ ou un téléphone réel.
2. Autoriser la notification si demandé (Android 13+).
3. Appuyer sur Démarrer : le chronomètre doit avancer chaque seconde, la notification se met à jour.
4. Appuyer sur Arrêter : le chronomètre s’arrête, la notification reste (car service toujours en vie).
5. Appuyer sur Réinitialiser : le temps revient à zéro.
6. Quitter l’application (bouton Accueil) : la notification reste visible et le chronomètre continue (Foreground Service).
7. Dans les paramètres système, vérifier que le service est listé dans les services en cours d’exécution.

Vérifier dans Logcat : aucune erreur, et les logs éventuels du service.


CONCLUSION

Ce laboratoire vous a permis de :

- Créer un Foreground Service obligatoire pour Android 8+.
- Gérer une notification dynamique qui s’actualise.
- Implémenter un Bound Service pour communiquer bidirectionnellement avec l’Activity.
- Comprendre START_STICKY et le cycle de vie des services.
- Maîtriser les bonnes pratiques (Handler, permissions, liaison).

Le Foreground Service est indispensable pour les tâches longues visibles par l’utilisateur (lecteur audio, chronomètre, suivi GPS). Ce code peut être réutilisé dans vos propres projets nécessitant un service persistant avec interface de contrôle.
