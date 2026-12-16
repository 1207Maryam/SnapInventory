# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** https://snapinventory-beih3uamxvrxzmbb9zvyxx.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   I chose confidence settings of 0.35 and 0.70. At 0.35, more objects were detected with higher counts, while at 0.70, low-confidence detections were filtered out, resulting in fewer objects and lower counts.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   The filter_predictions() function controls this behaviour. It keeps detections whose confidence score is greater than or equal to the selected threshold and removes those below it.
3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
  If the threshold is too low, incorrect objects may be counted, causing inaccurate inventory. If it's too high, real objects may be missed, leading to undercounting and missing equipment records.
