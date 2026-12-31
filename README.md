# tn-teacher-simulators.github.io

தமிழ்நாடு பள்ளிக் கல்வி ஆசிரியர்களின் **அனைத்துச் சிம்முலேட்டர்களும் ஒரே இடத்தில்** காட்டப்படும் மையப் பட்டியல் (org portal).

🔗 Live: https://tn-teacher-simulators.github.io/

## என்ன காட்டுகிறது?

ஒவ்வொரு பாட repo-வின் `submissions-manifest.json`, `leaderboard.json`, `prizes.json` ஆகியவற்றை உலாவியிலேயே (runtime-ல்) பெற்று, அனைத்துச் சிம்முலேட்டர்களையும் ஒரே அட்டவணையில் காட்டுகிறது:

| நெடுவரிசை | விவரம் |
|---|---|
| பாடத் தலைப்பு | எந்தப் பாடம் / துணைத் தலைப்பு |
| ஆசிரியர் பெயர் | ஆசிரியர், பள்ளி, மாவட்டம் |
| சிம்முலேசன் | சிம்முலேட்டர் தலைப்பு + நேரடி இயக்க இணைப்பு |
| மதிப்பெண் | ஆசிரியர் மதிப்பீட்டு சராசரி (100-க்கு), மதிப்பீடுகளின் எண்ணிக்கை, தரவரிசை / பரிசு |
| செயல்கள் | ▶ இயக்கு · ⭐ மதிப்பிடு · Gallery · info.json |

- தேடல், பாட வடிகட்டி, ஆசிரியர் வடிகட்டி, வரிசைப்படுத்தல் (பாடம் / மதிப்பெண் / ஆசிரியர்).
- மேலே உள்ள பாட அட்டைகள் ஒவ்வொரு பாட gallery-க்கும் நேரடி இணைப்பு.
- இது ஒரு நிலையான (static) பக்கம் — எந்த server-ம் database-ம் இல்லை; புதிய சமர்ப்பிப்பு / மதிப்பீடு deploy ஆனதும் தானாகவே புதுப்பிக்கப்படும்.

## தொடர்புடைய repos

- [oops](https://tn-teacher-simulators.github.io/oops/) · [database](https://tn-teacher-simulators.github.io/database/) · [sql-lesson-12](https://tn-teacher-simulators.github.io/sql-lesson-12/) · [python-with-csv](https://tn-teacher-simulators.github.io/python-with-csv/) · [python-with-cpp](https://tn-teacher-simulators.github.io/python-with-cpp/)

## Deploy

`main`-க்கு push ஆனதும் `.github/workflows/deploy-pages.yml` GitHub Pages-க்கு deploy செய்யும்.
