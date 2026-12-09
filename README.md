# European Parliament speeches

A repository that stores the dataset of the speeches given in the European Parliament (EP) plenary from July 2024 to November 2026, and sourced from the [EP API](https://data.europarl.europa.eu/en/developer-corner/opendata-api). 

### The repo contains three files:
1. Code_EP_speeches_API.ipynb: the sample notebook that can be used to get the speeches of a plenary meeting (or multiple).
2. speeches_26_11_2026.csv: sample .csv dataset that contains the speeches and the data on the speakers of the plenary of the 26th of November 2026.
3. European_parliament_speeches.csv.xz: the dataset that contains the speeches and the speaker data for the 10th period of the EP until November 2026.

### The dataset contains 17 columns (excluding the index):

| Column                   | Description                                                                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| activity_id              | Unique id of the speech/activity                                                                                                                         |
| activity_date            | Date of activity                                                                                                                                         |
| person_id                | Unique id of the speaker                                                                                                                                 |
| agenda_title             | Title of the agenda of the discussion                                                                                                                    |
| original_language        | Language defined by the EP as the original language that the speaker used (in multilingual speeches this is defined by the first language that was used) |
| original_speech          | The transcript of the speech                                                                                                                             |
| english_text             | Translation of the speech in English                                                                                                                     |
| secs                     | Seconds of duration of the speech                                                                                                                        |
| citizenship              | The nationality of the speaker                                                                                                                           |
| start                    | Time and date of the speech's start                                                                                                                      |
| end                      | Time and date of the speech's end                                                                                                                        |
| speaker_name             | Name of the speaker                                                                                                                                      |
| eu_political_party       | Political group the speaker is a part of in the EP                                                                                                       |
| national_political_party | National party the speaker is a member of                                                                                                                |
| gender                   | Gender                                                                                                                                                   |
| bday                     | Date of birth                                                                                                                                            |
| type                     | Classification as an "MEP" or "OTHER"                                                                                                                    |


### Code_EP_speeches_API.ipynb
This sample notebook contains three different sections. In the first we get most of the data (speeches, person_id, time). In the next section we get the details of the speakers. In the last one we use the activity_id to get the translations of the speeches into English. 
