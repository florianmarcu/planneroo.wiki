User-stories + transformare in backlog

* "Mi ar fi convenabil sa am aceleasi evenimente din calendar pe mai multe telefoane" -> Auth + Database + sincronizare intre dispozitive.
* "Am nevoie sa mi accesez taskurile de pe telefon si laptop" -> Interfata web
* "Prefer sa dau slide in stanga si in dreapta ecranului pentru a schimba lunile" -> left right finger gesture ca sa schimbam luna selectata
* "Cand merg la munte si nu am semnal la internet vreau ca aplicatia sa functioneze normal" -> facem local caching la date pentru ca aplicatia sa nu fie dependenta de server
* "Ar fi folositor daca imediat ce adaug un eveniment pe laptop acesta apre instant in telefon" -> sincronizare real-time client-server, fiecare modificare locala este uploadata in server si serverul updateaza fiecare instanta de client
* "Vreau sa adaug mai multe evenimente sau taskuri intr-o zi" -> folosim o lista de task-uri in loc de o singura instanta de task
* "Nu vreau sa ma loghez, as vrea s-o pot folosi si fara cont" -> autentificarea este optionala, stocam datele local, nu pe server

Build tool: 
* flutter
* gradle

Refactoring: 
* am adaugat structura de date List in Day pentru a avea mai multe task-uri conform unui user story
* am extras app drawer din HomePage intr-un fisier separat

Bug reporting:
* am folosit GitHub Issues

Teste:
* folderul de teste

Design patters:
* Movel-View, model: date; view: widget-urile din flutter