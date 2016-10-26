A partir des éléments collectés dans les issues, notamment https://github.com/jeantil/admission_post_bac/issues/26.
Rédaction en cours :

* spécifications fonctionnelles de l'application "admission post bac"
* modélisation des données : 
   * MCD (ou diagramme de classes UML), avec foreign key, primary key, contraintes et triggers
   * dictionnaire de données
   * nomenclature pour les abréviations dans le noms des champs et des tables
* les tests : jeu de données de test, éventuels scripts de test
* le code manquant : 
   * le code appelant la fonction
   * les quatre fonctions appelées dans la fonction PL/SQL.
   * la mise en oeuvre de la priorité académique
   * le couplage entre candidat et formation.
* le code vérifiant l'intégrité des données
   * la vérification que les différents numéros d'ordre des voeux (d'un voeu par rapport aux voeux groupés, d'un voeu par rapport à l'ensemble des voeux, etc.) est bien séquentiel et commence à 1.
   * plus généralement, la procédure de vérification de l'intégrité des données lorsqu'elle n'est pas garantie par la base.
* les données sur les formations et les groupes permettant de valider que le passage par la fonction six_voeu_L1 est justifié
* les autorisations : les documents précisant qui est autorisé à intervenir sur la base et à quelle conditions, ainsi que les procédures prévues.