Projekat koristi jednostavnu branching strategiju sa četiri glavna branch-a. Master branch sadrži stabilnu verziju aplikacije, spremnu za korišćenje. Development branch se koristi za svakodnevni razvoj novih funkcionalnosti, koje se spajaju u master nakon što su testirane. Svaka nova funkcionalnost se razvija u posebnoj feature grani (npr. feature/login), koja se nakon završetka spaja sa development putem Pull Requestova (PR-ova). Komitovi na feature granama treba da budu squashovani u jedan kako bi istorija bila pregledna. Takođe, koristi se rebase kako bi se održala čista istorija na development i master granama. Za hitne ispravke grešaka koristi se hotfix branch, koji se spaja sa oba master i development. Ova strategija omogućava organizovan razvoj i testiranje funkcionalnosti, uz održavanje stabilnosti projekta.

To create new origin 

- git checkout -b 001-UI-Setup
- git checkout main
- git branch - to se current branch
- git status
- git branch -d branch-name to delete local branch