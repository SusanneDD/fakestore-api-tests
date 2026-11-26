# Testautomatisering med Continuous Integration

**Författare:** Susanne Dahesh

## Inledning

När kod ändras eller nya funktioner läggs till behöver utvecklaren kontrollera att systemet fortfarande fungerar. Att testa allt manuellt efter varje ändring tar tid och det finns risk att fel missas. Continuous Integration (CI) och testautomatisering hjälper till att köra återkommande kontroller snabbare och mer konsekvent.

I rapporten beskriver jag vad CI och testautomatisering innebär, deras fördelar och utmaningar samt hur GitHub Actions kan användas för att köra tester automatiskt. Jag redovisar också mina automatiserade tester av SauceDemo och FakeStoreAPI.

## Vad är Continuous Integration?

Continuous Integration, förkortat CI, är en arbetsmetod där utvecklare ofta integrerar sina kodändringar i ett gemensamt repository. När ändringar skickas till repositoryt kan en automatiserad process bygga projektet och köra tester.

Syftet är att tidigt kontrollera att ändringarna fungerar tillsammans med den befintliga koden. Om en utvecklare exempelvis ändrar en inloggningsfunktion kan automatiska tester upptäcka om inloggningen eller andra testade funktioner slutar fungera.

### Fördelar med CI

- **Tidig upptäckt av fel:** Problem hittas när ändringen fortfarande är färsk och lättare att felsöka.
- **Bättre återkoppling:** Utvecklaren får snabbt veta om bygget eller testerna misslyckas.
- **Mindre manuellt arbete:** Återkommande kontroller kan köras automatiskt.
- **Enklare samarbete:** Problem som uppstår när kod från flera utvecklare kombineras kan upptäckas tidigare.
- **Jämnare kvalitet:** Samma kontroller körs på kodändringar i stället för att bero på att någon kommer ihåg att utföra dem manuellt.

### Utmaningar med CI

Det kan ta tid att konfigurera en pipeline och dess utvecklingsmiljö. Tester behöver också underhållas när systemets funktioner förändras. Tester som använder nätverk eller externa tjänster kan misslyckas på grund av tillfälliga avbrott, begränsningar eller skillnader mellan lokal miljö och CI-miljö. När testsviten växer kan den dessutom ta längre tid att köra.

## Vad är testautomatisering?

Testautomatisering innebär att kod och verktyg används för att kontrollera att ett system fungerar enligt förväntningarna, utan att en person behöver utföra varje kontroll manuellt. Ett webbläsartest kan till exempel öppna en inloggningssida, fylla i uppgifter, klicka på en knapp och kontrollera resultatet.

Vanliga testtyper är:

- **Enhetstester:** Kontrollerar en liten och avgränsad del av programmet, till exempel en funktion.
- **Integrationstester:** Kontrollerar att flera delar fungerar tillsammans, exempelvis att ett program kan skicka en HTTP-förfrågan till ett API och hantera svaret.
- **End-to-end-tester:** Kontrollerar ett användarflöde från början till slut, ofta genom en webbläsare.

Automatiserade tester kan köras upprepade gånger och ger konsekventa resultat. De ersätter inte all manuell testning, men kan minska upprepade manuella kontroller och hjälpa till att upptäcka regressioner.

## Kopplingen mellan testautomatisering och CI

Automatiserade tester är en viktig del av CI. När en utvecklare skickar upp en ändring kan CI-processen automatiskt bygga projektet och köra testsviten. Ett godkänt testresultat visar att de kontroller som ingår i testsviten passerar. Det garanterar däremot inte att alla delar av systemet är felfria. Om ett test misslyckas kan utvecklaren läsa loggarna och undersöka ändringen.

Utan automatiserade tester skulle fler kontroller behöva utföras manuellt efter varje ändring. Kombinationen av CI och testautomatisering ger därför snabbare återkoppling och en mer repeterbar utvecklingsprocess.

## Automatiserade tester med GitHub Actions

GitHub Actions kan köra automatiserade arbetsflöden när en händelse inträffar i ett repository. Ett workflow definieras i en YAML-fil under `.github/workflows/`. Filen anger bland annat när arbetsflödet ska köras, vilken miljö som ska användas och vilka kommandon som ska utföras.

Ett grundläggande arbetsflöde går till så här:

1. Koden och testfilerna placeras i ett GitHub-repository.
2. Testerna konfigureras så att de kan köras med projektets testverktyg.
3. En workflow-fil läggs i `.github/workflows/`.
4. Workflow-filen anger en utlösande händelse, exempelvis `push`.
5. Arbetsflödet hämtar koden och ställer in rätt utvecklingsmiljö.
6. Ett kommando, exempelvis `mvn test`, kör testerna.
7. Resultatet och loggarna granskas under fliken **Actions** på GitHub.

En grön markering innebär att arbetsflödets steg lyckades. En röd markering betyder att något steg misslyckades och att loggarna behöver granskas.

## Praktisk del 2 – Inloggningsfunktion

För del 2 använde jag Selenium WebDriver tillsammans med Java, Maven och JUnit 5 för att automatisera ett test av inloggningen på SauceDemo.

Testet öppnar inloggningssidan, fyller i användarnamnet `standard_user` och lösenordet `secret_sauce`, klickar på inloggningsknappen och kontrollerar att användaren kommer till produktsidan (`/inventory.html`) och att produktlistan visas. Webbläsaren stängs efter testet.

Testet körs med `mvn test`. Vid min körning blev resultatet `BUILD SUCCESS`.

**GitHub-repository för del 2:** [https://github.com/SusanneDD/saucedemo-tests](https://github.com/SusanneDD/saucedemo-tests)

## Praktisk del 3 – Integrationstest mot FakeStoreAPI

För del 3 skapade jag ett integrationstest med Java och JUnit 5. Testet skickar en GET-förfrågan till `https://fakestoreapi.com/products` och kontrollerar att svaret har HTTP-statuskod `200`.

GitHub Actions-workflowen finns i `.github/workflows/tests.yml`. Den startar vid varje push, använder Java 17 och kör `mvn test`. Testet använder en tidsgräns för nätverksanropet så att det inte väntar obegränsat om API:et inte svarar.

Vid lokal körning förväntas FakeStoreAPI returnera statuskod `200`. Enligt uppgiftsbeskrivningen kan API:et neka automatiserade anrop från GitHub Actions med statuskod `403`. Eftersom testet kontrollerar att statuskoden är `200` blir arbetsflödet då rött. Det är det förväntade resultatet om loggen visar att orsaken är just statuskod `403`, och inte ett annat fel.

**GitHub-repository för del 3:** https://github.com/SusanneDD/fakestore-api-tests

## Slutsats

CI och testautomatisering gör det lättare att kontrollera kodändringar och upptäcka fel tidigt. Automatiska tester minskar behovet av att upprepa samma manuella kontroller och ger snabb återkoppling när de körs i ett CI-arbetsflöde.

I den här uppgiften har jag använt Selenium för att automatisera ett webbläsarflöde och JUnit för att kontrollera ett API-anrop. GitHub Actions kan köra testerna automatiskt vid push. Tester behöver samtidigt underhållas, och resultat från externa tjänster måste tolkas tillsammans med loggarna.

## Källförteckning

- GitHub Docs – GitHub Actions: https://docs.github.com/en/actions
- GitHub Docs – Workflow syntax: https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions
- Selenium Documentation: https://www.selenium.dev/documentation/
- JUnit 5 User Guide: https://junit.org/junit5/docs/current/user-guide/
- SauceDemo: https://www.saucedemo.com/
- FakeStoreAPI: https://fakestoreapi.com/
