# LILLE STUDIO PRO

LILLE STUDIO PRO est un prototype de studio audio multipiste qui fonctionne dans le navigateur. Cette première étape se concentre volontairement sur **l’audio** : la création et l’édition MIDI ne sont pas incluses pour le moment.

## Démarrer

Ouvrez `index.html` dans un navigateur moderne, ou publiez le dépôt avec GitHub Pages. L’import audio et la lecture utilisent les API audio du navigateur. Pour enregistrer au microphone, servez la page en HTTPS ou depuis `localhost`, puis autorisez l’accès au microphone.

## Fonctionnalités actuelles

- Créer et gérer des pistes audio, régler leur volume, les mettre en sourdine ou en solo.
- Importer des fichiers audio décodables par le navigateur et afficher leur forme d’onde.
- Enregistrer une prise au microphone et l’ajouter à une piste.
- Placer le curseur, déplacer les clips, ajuster leur début et leur fin avec les poignées, et supprimer des clips.
- Lecture multipiste synchronisée au tempo, avec métronome et zoom de l’arrangement.
- Sauvegarde automatique locale dans le navigateur et export du mix en WAV.

Les données sont enregistrées sur l’appareil et dans le navigateur utilisés. Ce prototype n’est pas encore une station professionnelle complète : pas de MIDI, d’effets, de plugins VST, d’automation, de synchronisation externe ni de prise en charge garantie de tous les formats audio. Gardez une copie de vos fichiers sources.
