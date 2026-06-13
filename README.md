# AVA-

# ============================================================
#   l'oiseau vert - Directeur Arthur
#   Compatible PythonCodePad (iPhone) - Sans tkinter
# ============================================================

import os

# ==================== DONNEES ====================
CLASSES = [
    "1. 1ere Fondamentale",  "2. 2eme Fondamentale",  "3. 3eme Fondamentale",
    "4. 4eme Fondamentale",  "5. 5eme Fondamentale",  "6. 6eme Fondamentale",
    "7. 7eme Fond. (S1)",    "8. 8eme Fond. (S2)",    "9. 9eme Fond. (S3)",
    "10. Seconde (S4)"
]

mots_de_passe = {
    "directeur":  "arthur",
    "professeur": "prof"
}

eleves = [
    {"id":1,"nom":"Jean Pierre",  "classe":"1ere Fondamentale","parent":"Marie Pierre","v1":20500,"v2":15000,"v3":5000},
    {"id":2,"nom":"Sophie Duval", "classe":"3eme Fondamentale","parent":"Henri Duval", "v1":20500,"v2":0,    "v3":0},
    {"id":3,"nom":"Marc Louis",   "classe":"Seconde (S4)",     "parent":"Paul Louis",  "v1":20500,"v2":15000,"v3":0},
    {"id":4,"nom":"Clara Bien",   "classe":"2eme Fondamentale","parent":"Anne Bien",   "v1":0,    "v2":0,    "v3":0},
]

professeurs = [
    {"id":1,"nom":"Prof. Moreau", "matiere":"Mathematiques","classes":["1ere Fondamentale","2eme Fondamentale"]},
    {"id":2,"nom":"Prof. Laurent","matiere":"Francais",     "classes":["Seconde (S4)","3eme Fondamentale"]},
]

notes = [
    {"id":1,"eleve_id":1,"matiere":"Mathematiques","note":16,"trimestre":"T1"},
    {"id":2,"eleve_id":1,"matiere":"Francais",      "note":14,"trimestre":"T1"},
    {"id":3,"eleve_id":2,"matiere":"Sciences",      "note":18,"trimestre":"T1"},
]

prix_total = 35000
next_id = {"eleve":5,"prof":3,"note":4}

# ==================== UTILITAIRES ====================
def ligne(c="=", n=55): print(c * n)
def titre(t): ligne(); print(f"  {t}"); ligne()
def sep(): print("-" * 55)

def saisir(msg, defaut=None):
    try:
        val = input(f"  {msg}: ").strip()
        return val if val else defaut
    except EOFError:
        return defaut or ""

def saisir_int(msg, defaut=0, mini=None, maxi=None):
    while True:
        try:
            val = input(f"  {msg}: ").strip()
            if not val:
                return defaut
            n = int(val)
            if mini is not None and n < mini: print(f"  Min: {mini}"); continue
            if maxi is not None and n > maxi: print(f"  Max: {maxi}"); continue
            return n
        except ValueError:
            print("  Entrez un nombre entier.")

def choisir(liste, msg="Votre choix"):
    while True:
        try:
            c = int(input(f"  {msg}: "))
            if 1 <= c <= len(liste):
                return c - 1
            print(f"  Choisissez entre 1 et {len(liste)}")
        except ValueError:
            print("  Entrez un nombre.")

def pause(): input("\n  [Appuyez sur Entree pour continuer...]")

def statut_paiement(e):
    paid = e["v1"] + e["v2"] + e["v3"]
    reste = max(0, prix_total - paid)
    if reste == 0: return "✅ SOLDE",   reste
    if paid > 0:   return "⚠️  PARTIEL", reste
    return            "❌ IMPAYE",      reste

def mention(n):
    if n >= 16: return "Excellent"
    if n >= 14: return "Bien"
    if n >= 10: return "Passable"
    return "Insuffisant"

# ==================== ACCUEIL ====================
def ecran_accueil():
    while True:
        titre("🟢🐦  ETABLISSEMENT SCOLAIRE")
        print("     Directeur en Chef : Arthur\n")
        print("  Qui etes-vous ?\n")
        print("  [1] 🏫  Directeur Principal")
        print("  [2] 👩  Eleve")
        print("  [3] 📚  Professeur")
        print("  [0] Quitter")
        sep()
        choix = saisir("Votre choix")
        if choix == "1":   login_directeur()
        elif choix == "2": espace_eleve()
        elif choix == "3": login_professeur()
        elif choix == "0": print("\n  Au revoir !\n"); break
        else: print("  Choix invalide.")

# ==================== LOGIN ====================
def login_directeur():
    titre("🔒 CONNEXION DIRECTEUR")
    for _ in range(3):
        mdp = saisir("Mot de passe")
        if mdp == mots_de_passe["directeur"]:
            print("\n  ✅ Bienvenue, Directeur Arthur !")
            pause()
            menu_directeur()
            return
        print("  ❌ Mot de passe incorrect.")
    print("  Acces refuse.")
    pause()

def login_professeur():
    titre("🔒 CONNEXION PROFESSEUR")
    for _ in range(3):
        mdp = saisir("Mot de passe")
        if mdp == mots_de_passe["professeur"]:
            print("\n  ✅ Bienvenue !")
            pause()
            menu_professeur()
            return
        print("  ❌ Mot de passe incorrect.")
    print("  Acces refuse.")
    pause()

# ==================== ESPACE ELEVE ====================
def espace_eleve():
    titre("👩  ESPACE ELEVE")
    print("  Bienvenue ! Voici les classes disponibles :\n")
    for c in CLASSES:
        print(f"    {c}")
    print()
    print("  ⚠️  Notes et paiements confidentiels.")
    print("     Contactez le directeur pour plus d'infos.")
    pause()

# ==================== MENU DIRECTEUR ====================
def menu_directeur():
    while True:
        titre("🏫 TABLEAU DE BORD — DIRECTEUR ARTHUR")
        total   = len(eleves)
        payes   = sum(1 for e in eleves if e["v1"]+e["v2"]+e["v3"] >= prix_total)
        encaisse= sum(e["v1"]+e["v2"]+e["v3"] for e in eleves)
        du      = sum(max(0, prix_total-e["v1"]-e["v2"]-e["v3"]) for e in eleves)
        print(f"  Eleves inscrits  : {total}")
        print(f"  Ont paye         : {payes}")
        print(f"  N'ont pas paye   : {total - payes}  ← (confidentiel)")
        print(f"  Encaisse (HTG)   : {encaisse:,}")
        print(f"  Reste a percevoir: {du:,}")
        print(f"  Prix annuel      : {prix_total:,} HTG")
        sep()
        print("  [1] 👩  Gerer les Eleves")
        print("  [2] 📚  Gerer les Professeurs")
        print("  [3] 📝  Gerer les Notes")
        print("  [4] 💰  Finances & Paiements")
        print("  [5] 🔴  Voir eleves N'AYANT PAS paye")
        print("  [6] ⚙️   Modifier le prix de scolarite")
        print("  [7] 🔑  Changer les mots de passe")
        print("  [0] Retour accueil")
        sep()
        choix = saisir("Votre choix")
        if   choix == "1": menu_eleves()
        elif choix == "2": menu_profs()
        elif choix == "3": menu_notes()
        elif choix == "4": menu_finances()
        elif choix == "5": voir_non_payes()
        elif choix == "6": modifier_prix()
        elif choix == "7": changer_mots_de_passe()
        elif choix == "0": break
        else: print("  Choix invalide.")

# ==================== ELEVES ====================
def menu_eleves():
    while True:
        titre("👩  GESTION DES ELEVES")
        afficher_eleves()
        sep()
        print("  [1] Ajouter un eleve")
        print("  [2] Modifier un eleve")
        print("  [3] Supprimer un eleve")
        print("  [0] Retour")
        choix = saisir("Votre choix")
        if   choix == "1": ajouter_eleve()
        elif choix == "2": modifier_eleve()
        elif choix == "3": supprimer_eleve()
        elif choix == "0": break

def afficher_eleves(liste=None):
    if liste is None: liste = eleves
    if not liste:
        print("  Aucun eleve enregistre.")
        return
    print(f"\n  {'#':<3} {'NOM':<20} {'CLASSE':<22} {'STATUT':<12} {'RESTE'}")
    sep()
    for i, e in enumerate(liste, 1):
        st, reste = statut_paiement(e)
        print(f"  {i:<3} {e['nom']:<20} {e['classe']:<22} {st:<12} {reste:,} HTG")
    print()

def ajouter_eleve():
    titre("+ AJOUTER UN ELEVE")
    nom = saisir("Nom complet")
    if not nom: print("  Nom requis."); pause(); return
    parent = saisir("Nom du parent", "")
    print("\n  Choisissez la classe :")
    for i, c in enumerate(CLASSES, 1): print(f"    [{i}] {c}")
    idx = choisir(CLASSES, "Classe (numero)")
    classe = CLASSES[idx].split(". ", 1)[-1]
    print("\n  Versements (laisser vide = 0)")
    v1 = saisir_int("Versement 1 (max 20500 HTG)", 0, 0, 20500)
    v2 = saisir_int("Versement 2 (max 15000 HTG)", 0, 0, 15000)
    v3 = saisir_int("Versement 3 (max  5000 HTG)", 0, 0,  5000)
    eleves.append({"id":next_id["eleve"],"nom":nom,"classe":classe,
                   "parent":parent,"v1":v1,"v2":v2,"v3":v3})
    next_id["eleve"] += 1
    print(f"\n  ✅ Eleve '{nom}' ajoute avec succes !")
    pause()

def modifier_eleve():
    titre("✏️  MODIFIER UN ELEVE")
    afficher_eleves()
    if not eleves: pause(); return
    idx = choisir(eleves, "Numero de l'eleve a modifier")
    e = eleves[idx]
    print(f"\n  Eleve : {e['nom']}  |  Classe : {e['classe']}")
    print("  (Laisser vide = garder la valeur actuelle)\n")
    nom = saisir(f"Nouveau nom [{e['nom']}]") or e["nom"]
    parent = saisir(f"Parent [{e.get('parent','')}]") or e.get("parent","")
    print("\n  Choisissez la classe (0 = garder actuelle) :")
    for i, c in enumerate(CLASSES, 1): print(f"    [{i}] {c}")
    print("    [0] Garder :", e["classe"])
    try:
        ci = int(input("  Classe : ").strip())
        if 1 <= ci <= len(CLASSES):
            e["classe"] = CLASSES[ci-1].split(". ", 1)[-1]
    except: pass
    print(f"\n  Versements actuels : V1={e['v1']:,}  V2={e['v2']:,}  V3={e['v3']:,}")
    v1 = saisir_int(f"Versement 1 (actuel {e['v1']:,})", e["v1"], 0, 20500)
    v2 = saisir_int(f"Versement 2 (actuel {e['v2']:,})", e["v2"], 0, 15000)
    v3 = saisir_int(f"Versement 3 (actuel {e['v3']:,})", e["v3"], 0,  5000)
    e["nom"] = nom; e["parent"] = parent
    e["v1"] = v1;   e["v2"] = v2; e["v3"] = v3
    print(f"\n  ✅ Eleve '{nom}' modifie !")
    pause()

def supprimer_eleve():
    titre("🗑️  SUPPRIMER UN ELEVE")
    afficher_eleves()
    if not eleves: pause(); return
    idx = choisir(eleves, "Numero de l'eleve a supprimer")
    nom = eleves[idx]["nom"]
    conf = saisir(f"Confirmer suppression de '{nom}' ? (oui/non)")
    if conf.lower() == "oui":
        eleves.pop(idx)
        print(f"  ✅ '{nom}' supprime.")
    else:
        print("  Annule.")
    pause()

# ==================== PROFESSEURS ====================
def menu_profs():
    while True:
        titre("📚  GESTION DES PROFESSEURS")
        afficher_profs()
        sep()
        print("  [1] Ajouter un professeur")
        print("  [2] Modifier un professeur")
        print("  [3] Supprimer un professeur")
        print("  [0] Retour")
        choix = saisir("Votre choix")
        if   choix == "1": ajouter_prof()
        elif choix == "2": modifier_prof()
        elif choix == "3": supprimer_prof()
        elif choix == "0": break

def afficher_profs():
    if not professeurs: print("  Aucun professeur."); return
    print(f"\n  {'#':<3} {'NOM':<22} {'MATIERE':<18} CLASSES")
    sep()
    for i, p in enumerate(professeurs, 1):
        cls = ", ".join(p.get("classes", []))
        print(f"  {i:<3} {p['nom']:<22} {p['matiere']:<18} {cls}")
    print()

def ajouter_prof():
    titre("+ AJOUTER UN PROFESSEUR")
    nom = saisir("Nom complet")
    if not nom: print("  Nom requis."); pause(); return
    mat = saisir("Matiere enseignee", "")
    print("\n  Choisissez les classes (separees par virgule, ex: 1,3,5)")
    for i, c in enumerate(CLASSES, 1): print(f"    [{i}] {c}")
    raw = saisir("Classes (numeros)")
    cls = []
    try:
        for x in raw.split(","):
            i = int(x.strip()) - 1
            if 0 <= i < len(CLASSES):
                cls.append(CLASSES[i].split(". ", 1)[-1])
    except: pass
    professeurs.append({"id":next_id["prof"],"nom":nom,"matiere":mat,"classes":cls})
    next_id["prof"] += 1
    print(f"\n  ✅ Professeur '{nom}' ajoute !")
    pause()

def modifier_prof():
    titre("✏️  MODIFIER UN PROFESSEUR")
    afficher_profs()
    if not professeurs: pause(); return
    idx = choisir(professeurs, "Numero du professeur")
    p = professeurs[idx]
    print(f"\n  Professeur : {p['nom']}")
    nom = saisir(f"Nouveau nom [{p['nom']}]") or p["nom"]
    mat = saisir(f"Matiere [{p['matiere']}]") or p["matiere"]
    print("\n  Nouvelles classes (laisser vide = garder actuelles)")
    for i, c in enumerate(CLASSES, 1): print(f"    [{i}] {c}")
    raw = saisir("Classes (numeros, vide=garder)")
    if raw:
        cls = []
        try:
            for x in raw.split(","):
                i = int(x.strip()) - 1
                if 0 <= i < len(CLASSES):
                    cls.append(CLASSES[i].split(". ", 1)[-1])
        except: pass
        p["classes"] = cls
    p["nom"] = nom; p["matiere"] = mat
    print(f"  ✅ Professeur '{nom}' modifie !")
    pause()

def supprimer_prof():
    titre("🗑️  SUPPRIMER UN PROFESSEUR")
    afficher_profs()
    if not professeurs: pause(); return
    idx = choisir(professeurs, "Numero du professeur")
    nom = professeurs[idx]["nom"]
    conf = saisir(f"Confirmer suppression de '{nom}' ? (oui/non)")
    if conf.lower() == "oui":
        professeurs.pop(idx)
        print(f"  ✅ '{nom}' supprime.")
    else:
        print("  Annule.")
    pause()

# ==================== NOTES ====================
def menu_notes():
    while True:
        titre("📝  GESTION DES NOTES  (Directeur seulement)")
        afficher_notes()
        sep()
        print("  [1] Ajouter une note")
        print("  [2] Modifier une note")
        print("  [3] Supprimer une note")
        print("  [0] Retour")
        choix = saisir("Votre choix")
        if   choix == "1": ajouter_note()
        elif choix == "2": modifier_note()
        elif choix == "3": supprimer_note()
        elif choix == "0": break

def afficher_notes(liste=None):
    if liste is None: liste = notes
    if not liste: print("  Aucune note."); return
    print(f"\n  {'#':<3} {'ELEVE':<20} {'MATIERE':<18} {'NOTE':<8} {'MENTION':<12} TRI")
    sep()
    for i, n in enumerate(liste, 1):
        e = next((x for x in eleves if x["id"] == n["eleve_id"]), None)
        nom_e = e["nom"] if e else "Inconnu"
        print(f"  {i:<3} {nom_e:<20} {n['matiere']:<18} {n['note']}/20   {mention(n['note']):<12} {n['trimestre']}")
    print()

def ajouter_note():
    titre("+ AJOUTER UNE NOTE")
    if not eleves: print("  Aucun eleve."); pause(); return
    print("  Choisissez l'eleve :")
    for i, e in enumerate(eleves, 1): print(f"    [{i}] {e['nom']} — {e['classe']}")
    idx = choisir(eleves, "Eleve")
    mat = saisir("Matiere")
    note_val = saisir_int("Note (0-20)", 0, 0, 20)
    tri = saisir("Trimestre (T1/T2/T3)", "T1")
    notes.append({"id":next_id["note"],"eleve_id":eleves[idx]["id"],
                  "matiere":mat,"note":note_val,"trimestre":tri})
    next_id["note"] += 1
    print(f"  ✅ Note ajoutee : {note_val}/20 — {mention(note_val)}")
    pause()

def modifier_note():
    titre("✏️  MODIFIER UNE NOTE")
    afficher_notes()
    if not notes: pause(); return
    idx = choisir(notes, "Numero de la note")
    n = notes[idx]
    e = next((x for x in eleves if x["id"] == n["eleve_id"]), None)
    print(f"\n  Note de : {e['nom'] if e else '?'}  |  {n['matiere']}  |  {n['note']}/20  |  {n['trimestre']}")
    mat = saisir(f"Matiere [{n['matiere']}]") or n["matiere"]
    note_val = saisir_int(f"Note [{n['note']}]", n["note"], 0, 20)
    tri = saisir(f"Trimestre [{n['trimestre']}]") or n["trimestre"]
    n["matiere"] = mat; n["note"] = note_val; n["trimestre"] = tri
    print(f"  ✅ Note modifiee : {note_val}/20 — {mention(note_val)}")
    pause()

def supprimer_note():
    titre("🗑️  SUPPRIMER UNE NOTE")
    afficher_notes()
    if not notes: pause(); return
    idx = choisir(notes, "Numero de la note a supprimer")
    conf = saisir("Confirmer ? (oui/non)")
    if conf.lower() == "oui":
        notes.pop(idx)
        print("  ✅ Note supprimee.")
    else:
        print("  Annule.")
    pause()

# ==================== FINANCES ====================
def menu_finances():
    while True:
        titre("💰  FINANCES & PAIEMENTS")
        print(f"  Prix annuel : {prix_total:,} HTG")
        print(f"  V1 = 20 500 HTG  |  V2 = 15 000 HTG  |  V3 = 5 000 HTG\n")
        print(f"  {'NOM':<20} {'CLASSE':<22} {'V1':>8} {'V2':>8} {'V3':>6} {'RESTE':>10} STATUT")
        sep()
        for e in eleves:
            st, reste = statut_paiement(e)
            print(f"  {e['nom']:<20} {e['classe']:<22} {e['v1']:>8,} {e['v2']:>8,} {e['v3']:>6,} {reste:>10,} {st}")
        print()
        sep()
        print("  [1] Modifier le paiement d'un eleve")
        print("  [0] Retour")
        choix = saisir("Votre choix")
        if choix == "1": modifier_paiement_eleve()
        elif choix == "0": break

def modifier_paiement_eleve():
    titre("💰  MODIFIER PAIEMENT")
    afficher_eleves()
    if not eleves: pause(); return
    idx = choisir(eleves, "Numero de l'eleve")
    e = eleves[idx]
    print(f"\n  Eleve : {e['nom']}")
    print(f"  V1 actuel : {e['v1']:,}  (max 20 500)")
    print(f"  V2 actuel : {e['v2']:,}  (max 15 000)")
    print(f"  V3 actuel : {e['v3']:,}  (max  5 000)")
    print()
    e["v1"] = saisir_int(f"Nouveau V1", e["v1"], 0, 20500)
    e["v2"] = saisir_int(f"Nouveau V2", e["v2"], 0, 15000)
    e["v3"] = saisir_int(f"Nouveau V3", e["v3"], 0,  5000)
    st, reste = statut_paiement(e)
    print(f"\n  ✅ Paiement mis a jour !  Reste : {reste:,} HTG  {st}")
    pause()

def voir_non_payes():
    titre("🔴  ELEVES N'AYANT PAS PAYE  (Confidentiel)")
    non_p = [e for e in eleves if e["v1"]+e["v2"]+e["v3"] < prix_total]
    if not non_p:
        print("  ✅ Tous les eleves ont paye !")
    else:
        print(f"  {'NOM':<22} {'CLASSE':<22} {'PAYE':>10} {'RESTE':>10}")
        sep()
        for e in non_p:
            paid = e["v1"]+e["v2"]+e["v3"]
            reste = prix_total - paid
            print(f"  {e['nom']:<22} {e['classe']:<22} {paid:>10,} {reste:>10,} HTG")
    pause()

def modifier_prix():
    global prix_total
    titre("⚙️  MODIFIER LE PRIX DE SCOLARITE")
    print(f"  Prix actuel : {prix_total:,} HTG")
    nouveau = saisir_int("Nouveau prix (HTG)", prix_total, 1)
    prix_total = nouveau
    print(f"  ✅ Prix mis a jour : {prix_total:,} HTG")
    pause()

# ==================== MENU PROFESSEUR ====================
def menu_professeur():
    while True:
        titre("📚  ESPACE PROFESSEUR  (Lecture seule)")
        print("  [1] Voir les notes des eleves")
        print("  [2] Voir la liste des eleves")
        print("  [0] Retour")
        choix = saisir("Votre choix")
        if   choix == "1": prof_voir_notes()
        elif choix == "2": prof_voir_eleves()
        elif choix == "0": break

def prof_voir_notes():
    titre("📝  NOTES DES ELEVES  (lecture seule)")
    print("  ⚠️  Seul le Directeur peut modifier les notes.\n")
    print("  Filtrer par classe ? (laisser vide = toutes)")
    for i, c in enumerate(CLASSES, 1): print(f"    [{i}] {c}")
    raw = saisir("Classe (numero ou vide)")
    filtre = None
    if raw:
        try:
            i = int(raw) - 1
            if 0 <= i < len(CLASSES):
                filtre = CLASSES[i].split(". ", 1)[-1]
        except: pass
    liste = notes
    if filtre:
        liste = [n for n in notes if (
            next((e for e in eleves if e["id"] == n["eleve_id"]), {}).get("classe") == filtre
        )]
    afficher_notes(liste)
    pause()

def prof_voir_eleves():
    titre("👩  LISTE DES ELEVES  (lecture seule)")
    print(f"  {'#':<3} {'NOM':<25} CLASSE")
    sep()
    for i, e in enumerate(eleves, 1):
        print(f"  {i:<3} {e['nom']:<25} {e['classe']}")
    print()
    pause()

# ==================== LANCEMENT ====================
if __name__ == "__main__":
    ecran_accueil()
