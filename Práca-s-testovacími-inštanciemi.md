Predpokladáme, že každý issue má názov obsahujúci na začiatku prefix `issue-<číslo issue v názve branch-u>`

1. Napoj sa na server cez **ssh** na server `space.nexteria.sk` pod užívateľom `ubuntu`

2. Na sledovanie vyťaženosti CPU a RAM systému použi príkaz `htop` (na základe toho sa rozhodnem, či je OK vytvoriť ďalšiu inštanciu)

3. Nová inštancia sa vytvára spustením nasledujúceho príkazu, pod root-ovým užívateľom

   ```
   $ /home/ubuntu/scripts/create-testenv.sh <názov branch-e>
   ```

   napríklad

   ```
   sudo /home/ubuntu/scripts/create-testenv.sh issue-61-umoznit-vytvorit-lektora-aj-bez-emailu-a-telefonneho-cisla
   ```

4. Po ukončéní procesu vytvárania bude inštancia dostupná na cez webový prehliadač na stránke

   ```
   http://issue-<číslo issue v názve branch-u>.test.space.nexteria.sk/
   ```

   napríklad

   ```
   http://issue-61.test.space.nexteria.sk/
   ```

5. Pre účely testovania sú v každej takto vytvorenej inštancii dostupní dvaja užívatelia:

   * **Administrátor**
     * login (email): `admin@nexteria.sk`
     * heslo: `admin.nexteria`

   * **Užívateľ**
     * login (email): `tester_1@nxspace.sk`
     * heslo: `tester1.nexter`

6. Po ukončení testovania je možné inštanciu odstrániť zavolaním príkazu, pod root-ovým užívateľom

   ```
   /home/ubuntu/scripts/delete-testenv.sh issue-<číslo issue v názve branch-u>
   ```

   napríklad

   ```
   sudo /home/ubuntu/scripts/delete-testenv.sh issue-61
   ```