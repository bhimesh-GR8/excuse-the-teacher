# Make the Excuse 
[Play here](https://excuse-the-teacher.vercel.app)

**A game about lying to your teacher.**

Mrs. Pruitt is waiting. Your homework is missing, and she wants an explanation. Come up with convincing excuses, answer her questions, and try to survive six rounds without losing all her patience.

But be careful. Mrs. Pruitt remembers everything you say.

##  How to Play

1. Click **Start Excusing** to begin.

2. Mrs. Pruitt will ask why you haven’t completed your homework.

3. Type an excuse, in the text box. Click **Say it** (or press Enter).

4. Mrs. Pruitt will judge your excuse. React accordingly.

5. Answer her follow-up questions. Try to keep her patience above zero.

6. Survive all six rounds to escape detention!

## Mrs Pruitt’s way of marking

Mrs Pruitt’s way of marking is carried out by the games JavaScript only. It involves keyword and pattern recognition.

specific words and phrases and the round’s off‑limits subject have particular impact. If there isn’t a category, then the game checks whether the response is a greeting, nonsense or too short or too long. After that, it applies a score.

Within a range, scores are assigned at random to each category. Then, rule based rules are applied to adjust these scores for specifics, good manners, round‑specific elements, revisiting subjects and conflicting information. High‑scoring category pairings are also recognised.

Responses are chosen from a set list. Some responses are also generated randomly. When appropriate, there is a 35 % probability that a reference will be made to one’s excuse in the same category.
for example: 

- “My dog chewed it” matches **pets**.
- “The printer jammed” matches **technology**.
- “I had the flu” matches **sickness**.
- “I had soccer practice” matches **sports**.
- “A storm knocked out the power” matches **weather**.
- “I felt overwhelmed” matches **stress**.


## Features

- Six rounds of gameplay.
- Multiple excuse. Randomized teacher responses.
- Memory-based replies and repeated excuse detection.
- assigned banned topics.
- Two one‑time special items.
- Illustrated portrait of Mrs. Pruitt.
- patience meter.
- Final grades and game receipts.
- Responsive design.
- No external game. Framework.
- Uses Font Bagel Fat One and Bricolage Grotesque. (idk if this is necessary)


```text
make-the-excuse/
│
├── index.html    # Game structure and content
├── style.css     # Styling, layout and animations
└── script.js     # Game logic and interactions
```

## How to Install & Use Locally

1. Clone this repository:
   ```bash
   git clone YOUR_REPOSITORY_URL
   ```
2. Open the project folder.
3. Make sure all three files are in the same directory.
4. Open `index.html` in your browser.


**Good luck. Mrs. Pruitt is not an easy teacher to convince.**

*And please, don't use the dog excuse again.*
