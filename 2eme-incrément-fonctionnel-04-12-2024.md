compétences visée PY2.1-2.6 : Ajout décorateur: 
```python
@require_active_user
    def reviser_set_flashcards(self):
        if not self.utilisateur_actif:
            messagebox.showerror("Erreur", "Veuillez d'abord sélectionner un utilisateur.")
            return
```

 générateur : 
```python
        def flashcard_generator(cards):
            for card in cards:
                yield card

        flashcard_gen = flashcard_generator(flashcards)

        session_window = tk.Toplevel(self.root)
        session_window.title("Session de Révision")
        session_window.geometry("400x300")

        bonnes_reponses = [0]
        current_flashcard = [None]
```

 et fonction lambda 