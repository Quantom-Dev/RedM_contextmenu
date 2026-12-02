# qt_contextmenu

Menu contextuel pour **RedM**, dans l'esprit d'ox_target : maintiens **Alt**, fais un **clic droit** sur un joueur, ton cheval, un PNJ, un objet, un lieu ou même le ciel, et toutes les actions disponibles s'affichent. Fini les commandes à retenir.

Gratuit · par **Quantom Script**

## Fonctionnalités

- **Toi** : ton nom et ton ID, copier ton ID, + tes propres raccourcis (config)
- **Joueur** : son nom et son ID, copier son ID, + tes raccourcis (`{id}` = ID du joueur visé)
- **Ton cheval** : actions de ton choix sur ta monture (sacoches, renvoyer…), branchées sur ton système d'écurie
- **Staff** (permission ACE) : aller à / amener, geler, soigner, réanimer, expulser · sur soi : noclip, invincible, invisible, aller au marqueur, revenir à sa position, panel admin
- **Ciel** : heure et prévisions pour tous · staff : changer l'heure (7 moments) et la météo (12 météos) du serveur via weathersync
- **API façon ox_target** : ajoute tes actions sur des modèles, entités, zones, PNJ ou n'importe quel point du monde depuis tes autres ressources

## Compatibilité

- Framework : **standalone** (fonctionne avec VORP, RSG ou sans framework)
- Dépendances : **aucune**
- Facultatif : `ox_lib` (notifications plus jolies, détecté automatiquement) · `weathersync` (menu heure / météo)

## Installation

1. Place le dossier `qt_contextmenu` dans `resources/`.
2. Dans `server.cfg` :
   ```cfg
   ensure qt_contextmenu

   # outils staff
   add_ace group.admin qt_contextmenu.staff allow
   ```
3. Adapte `config.lua` (touche, raccourcis, actions du cheval, commande du panel admin…).

## Utilisation

| Action | Effet |
|---|---|
| Maintenir **Alt** | Affiche la souris |
| **Clic droit** sur une cible | Ouvre le menu |
| **Clic gauche** | Choisit une action |
| **Échap** / clic dans le vide | Ferme le menu |

## Ajouter des raccourcis sans coder

Dans `config.lua` :

```lua
Config.Moi.Raccourcis = {
    { label = 'Inventaire', icon = 'fa-solid fa-box-open', command = 'inventaire' },
}

Config.Joueur.Raccourcis = {
    { label = 'Donner de l\'argent', icon = 'fa-solid fa-coins', command = 'give {id}' },
}

Config.Cheval.Actions = {
    { label = 'Ouvrir les sacoches', icon = 'fa-solid fa-suitcase', command = 'sacoches' },
}
```

Chaque raccourci accepte `command`, `event` (client) ou `serverEvent`, et `ressource = 'nom'` pour ne s'afficher que si cette ressource est démarrée. Icônes : [Font Awesome](https://fontawesome.com/search?ic=free).

## API (exports client)

```lua
exports.qt_contextmenu:addModel(`p_campfire01x`, {
    {
        name = 'mon_feu',
        label = 'Se réchauffer',
        icon = 'fa-solid fa-fire',
        distance = 2.0,
        onSelect = function(data) print('feu', data.entity) end,
    },
})
```

| Export | Cible |
|---|---|
| `addGlobalSelf` / `addGlobalPlayer` / `addGlobalPed` / `addGlobalHorse` / `addGlobalAnimal` / `addGlobalVehicle` / `addGlobalObject` | Toutes les entités de ce type |
| `addGlobalWorld` | N'importe quel point visé (entité ou sol) |
| `addGlobalSky` | Le ciel (rien sous la souris) |
| `addModel(models, options)` | Un ou plusieurs modèles |
| `addEntity(netIds, options)` / `addLocalEntity(entities, options)` | Entités précises |
| `addSphereZone({ name, coords, radius, options })` | Zone sphérique |
| `addBoxZone({ name, coords, size, rotation, options })` | Zone rectangulaire |
| `remove…` (même nom), `removeZone(id)` | Retirer |
| `disable(true/false)` · `isActive()` | Couper le menu · savoir si la souris est affichée |

Les actions ajoutées par une ressource sont retirées automatiquement quand elle s'arrête.

**Champs d'une action**

| Champ | Rôle |
|---|---|
| `name` | Nom unique (pour la retirer) |
| `label` | Texte, ou `function(data)` |
| `icon` | Icône Font Awesome, ou `function(data)` |
| `distance` | Distance max (sinon `Config.DistanceDefaut`) |
| `canInteract` | `function(entity, distance, coords, name, data)` → `true` pour afficher |
| `onSelect` · `event` · `serverEvent` · `command` · `export` | Ce qui se passe au clic |
| `options` | Sous-menu |
| `checkbox` + `checked` | Case à cocher (`data.checked` dans `onSelect`) |
| `rightText` | Petit texte gris à droite |
| `text` | Ligne de titre non cliquable |
| `separator` | Trait de séparation au-dessus |
| `keepOpen` | Le menu reste ouvert après le clic |
| `order` | Ordre d'affichage (50 par défaut) |

`data` contient : `entity, coords, distance, kind, model, netId, serverId, zone, name, checked`.

## Support

Une question ou un bug ? Ouvre une *issue* sur ce dépôt ou un ticket sur le Discord Quantom Script.
# RedM_contextmenu
