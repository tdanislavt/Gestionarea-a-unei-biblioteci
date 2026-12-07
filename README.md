# Aplicație desktop pentru gestiunea unei biblioteci

Proiect de proiectare a unei aplicații desktop de bibliotecă: designul interfeței în Figma, diagrama UML Use Case și descrierea arhitecturii. Repository-ul conține documentația, nu codul aplicației.

**Autor:** Safronii Daniil, grupa P-2522, CEITI

## Design în Figma

[Deschide designul în Figma](https://www.figma.com/design/xljGab7c0AJYSrb6ke4Iyt/Untitled?node-id=2-17)

| Ecran | Conținut |
|---|---|
| Log In | Username sau email, parolă, buton de autentificare, Sign Up, autentificare cu Google |
| Sign Up | Nume și prenume, data nașterii, email, username, parolă |
| Ecran principal | Bară de căutare, panou pentru rezultate, buton de setări |
| Meniu setări | Register new book, Check in book, Check out book, More settings, Log out |

## Diagrama UML Use Case

![Diagrama Use Case](images/diagrama-use-case.png)

- **Utilizator:** își creează cont, se autentifică, caută cărți, deschide setările și se deconectează.
- **Bibliotecar:** moștenește acțiunile utilizatorului; înregistrează cărți noi, le eliberează și le primește înapoi.
- **Serviciul Google:** sistem extern pentru autentificare.

Autentificarea include validarea datelor, iar eliberarea unei cărți include verificarea disponibilității.

## Arhitectura propusă

![Arhitectura aplicației](images/arhitectura.png)

| Nivel | Rol |
|---|---|
| Prezentare (UI) | Ferestrele aplicației, preluarea și afișarea datelor |
| Logica de afaceri | `AuthService`, `BookService`, `LoanService` |
| Acces la date | `UserRepository`, `BookRepository`, `LoanRepository` |
| Baza de date | Utilizatori, cărți, împrumuturi |

### Model de date

- **Utilizator:** id, nume, prenume, data_nasterii, email, username, parola_hash, rol
- **Carte:** id, titlu, autor, isbn, status
- **Împrumut:** id, id_utilizator, id_carte, data_eliberare, termen, data_returnare

### Securitate

- Parolele se păstrează doar ca hash (bcrypt sau Argon2).
- Autentificarea Google folosește OAuth 2.0.
- Gestiunea cărților este permisă doar bibliotecarului.

## GitHub: structura repository-ului

GitHub este folosit pentru păstrarea și prezentarea documentației proiectului.

```
.
├── README.md
├── docs/
│   ├── 1_Biblioteca_Diagrama_UseCase.docx
│   └── 2_Biblioteca_Arhitectura.docx
└── images/
    ├── diagrama-use-case.png
    └── arhitectura.png
```

- [Document 1: diagrama Use Case](docs/1_Biblioteca_Diagrama_UseCase.docx)
- [Document 2: arhitectura](docs/2_Biblioteca_Arhitectura.docx)
