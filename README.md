# Latino Face Presentation Attack Detection Dataset: 3,402 Videos of 3 People
Real people, printed masks, silicone masks and replayed videos — recorded on 3 smartphones for testing face anti-spoofing systems. The full dataset has **3,402 videos**; this repository holds a free preview of 1 person.

**[Request the full dataset](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)**

![Videos of one person with and without attacks](latino-face-presentation-attack-detection_latino-pad-example-237S-silicone.jpg)

## What's Inside
- **3,402** videos (2,325 MP4, 1,077 MOV)
- **3** Latino people: 2 women, 1 man
- Ages 32–34
- **1,018–1,216** videos per person
- **17** scenarios: 1 without attack + 16 attacks; each person has 15–17 of them (silicone masks — 2 of the 3 people)
- **3** smartphones: Samsung Galaxy A53, iPhone 14, OPPO A18
- **10** replay screens: phones, tablets, laptops, monitors
- **8** backgrounds, **6** camera positions, **2** shooting distances
- Wearable attributes in 2,870 videos: wigs, glasses, beards, scarves, hoods, hats
- Recorded by the Unidata team in a rented studio

## Videos per Scenario

| Code | Scenario | Videos |
|---|---|---|
| 1 | No attack (genuine person) | 630 |
| 2.2 | 2D mask on a table, cropped along the contour | 240 |
| 3.1 | 2D mask on a table, wrapped around a cylinder | 96 |
| 3.2 | 2D mask worn by a person, eyes not cut out | 288 |
| 4.1 | 2D mask worn by a person, attributes on the photo | 144 |
| 5.2 | 2D mask on a stand, attributes printed on the photo | 120 |
| 6.1 | 2D mask worn by a person, eyes cut out, without attributes | 72 |
| 6.2 | 2D mask on a stand, printed background | 120 |
| 7.1 | 2D mask worn by a person, eyes cut out, with attributes | 72 |
| 7.2 | 2D mask on a stand, printed background, second device | 120 |
| 8.1 | 2D mask with voluminous face parts | 144 |
| 8.2 | Silicone mask | 198 |
| 9.2 | Silicone mask, second device | 198 |
| 9.1 | Replay on a monitor | 240 |
| 10.1 | Replay on a phone | 240 |
| 11.1 | Replay on a tablet | 240 |
| 12.1 | Replay on a laptop | 240 |
| | **Total** | **3,402** |

![Dataset statistics](latino-face-presentation-attack-detection_latino-pad-statistics.png)

## Metadata

| Field | Description |
|---|---|
| id_person | Person ID. Person-level fields (gender, age, ethnos) are the same in all videos of one person |
| gender | Gender: female, male |
| age | Age in years |
| ethnos | Ethnicity: Latinos |
| attack_number | Scenario code: 1 = no attack, 2.2–12.1 = attack scenarios |
| attack_name | Scenario description |
| video | Video number; matches the last part of the file name |
| background | Background behind the person or mask (8 values: fabrics, photo backgrounds, brick wall, wallpaper); N/A for replay on a monitor or laptop |
| camera_position | Straight, At eye level, Above, From below, On the left, On the right |
| view | Shooting distance: Close, Very close |
| paper | Paper of the printed mask: Matte, Glossy; N/A for other scenarios |
| attributes | Wig, Glasses, Beard, Scarf, Hood, Hat with the item number, joined with "+"; "Without attributes" if none |
| light | Lighting color in selected 2D mask scenarios: Cold, Warm; N/A otherwise |
| capture_device | Smartphone that recorded the video |
| demo_device | Screen that showed the replayed video; N/A for non-replay scenarios |

## Files in This Repository
- `237S/` — 17 videos: no attack + 16 attacks, including silicone masks
- `latino_pad_sample_metadata.csv` — metadata for all 17 preview videos

## Where It Helps
- Liveness detection and face anti-spoofing for eKYC and remote onboarding
- Pre-certification testing of PAD algorithms for iBeta Level 2 / ISO/IEC 30107-3 (APCER, BPCER). The dataset alone does not establish certification
- Detection of 2D mask, silicone mask and replay attacks
- Robustness checks across smartphones, backgrounds, camera angles and wearable attributes

## Related Datasets
- [iBeta Level 1 Dataset](https://unidata.pro/datasets/ibeta-level-1-video-attacks/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)
- [iBeta Level 2 Dataset](https://unidata.pro/datasets/ibeta-level-2-video-attacks/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)
- [Anti-Spoofing Real Videos Dataset](https://unidata.pro/datasets/face-anti-spoofing/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)
- [Synthetic Passports Dataset](https://unidata.pro/datasets/synthetic-passports/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)
- [Asian Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/asian-face-presentation-attack-detection/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)
- [African Face Presentation Attack Detection Dataset](https://unidata.pro/datasets/african-face-presentation-attack-detection/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)

## Contact
Full dataset, pricing and custom data collection: **[UniData](https://unidata.pro/datasets/latino-face-presentation-attack-detection/?utm_source=github-biometrics&utm_medium=referral&utm_campaign=latino-face-liveness-detection)**
