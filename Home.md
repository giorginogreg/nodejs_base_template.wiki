# Goal
- Creazione API CRUD per gestione entità, con test integrati
- (opz.) creazione swagger API


In questo template verranno creati due modelli / domini base:
- Utente
- Pagina

Il sistema sarà precaricato di un utente base.

# Utente
L'utente può:
- Creare | Modificare | Eliminare un utente
- In base al ruolo / permesso, può creare | modificare | eliminare una pagina

L'utente ha:
- Un nome
- Un email
- Una password
- Dei permessi
- Dei ruoli

# Pagina
Una pagina ha:
- un titolo
- un contenuto
- Una data di creazione

Moduli e dipendenze usate:
- Jest
- Database Postgres
- Prisma
- Typescript

# Concetti usati
- Controller
- Database, seeder e migrations
- Service
- Repository


---

Creare controller, services, router, inserire server.ts
