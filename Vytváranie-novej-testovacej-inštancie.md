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

4. Po ukončení testovania je možné inštanciu odstrániť zavolaním príkazu, pod root-ovým užívateľom

   ```
   /home/ubuntu/scripts/delete-testenv.sh issue-<číslo issue v názve branch-u>
   ```

   napríklad

   ```
   sudo /home/ubuntu/scripts/delete-testenv.sh issue-61
   ```