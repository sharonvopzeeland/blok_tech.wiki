# 🏟 Database Structure
In een database kan je gegevens ophalen en inzetten. Je kan verschillende collecties maken met veel gegevens. Ik heb gebruik gemaakt van MongoDB, deze werd aangeraden door school. In mijn database heb ik een collectie 'profielen' waarin ik een aantal profielen heb staan, ook kan je in mijn app een profiel aanmaken en deze zal gestuurd worden naar de database. Op basis van wat voor hobby je hebt, krijg je mensen terug vanuit de database met dezelfde hobby.

### Collectie
Ik heb dus een collectie 'profielen gemaakt, hierin staan een aantal gegevens van verschillende mensen die ik zelf bedacht heb. In zo'n collectie kan je een .JSON bestand uploaden met daarin de gegevens. Ik heb image, naam, email, leeftijd, hobby en omgeving. Zo ziet een zo'n profiel eruit:

`{`
    `"url": "jopie.jpeg",`
    `"naam": "Jopie",`
    `"email": "jopie123@gmail.com",`
    `"leeftijd": 81,`
    `"hobby": "Puzzelen",`
    `"omgeving": "Noord-Holland"`
  `}`

