# SNAP-PYQs
{
  "questions": [
    // --- SNAP 2024 (General English) ---
    {
      "questionNumber": 1,
      "question": "In the question below, each passage consists of six sentences. The first (S1) and sixth (S6) sentences are fixed. The middle four sentences P, Q, R, S are jumbled. Find the proper order of the four sentences. S1: The library is a place where knowledge is preserved and shared with all. P: Students and researchers often visit to find useful information for their studies. Q: It houses thousands of books, journals, and digital resources on various subjects. R: The peaceful environment helps visitors focus and absorb knowledge effectively. S: Librarians play a crucial role in organizing and maintaining these resources. S6: Thus, the library serves as a treasure trove of wisdom for generations.",
      "imageUrl": null,
      "answerOptions": [
        {
          "text": "(a) RSQP",
          "rationale": "Incorrect sequence. The focus must transition logically from the library's contents to its management and users.",
          "isCorrect": false
        },
        {
          "text": "(b) PQRS",
          "rationale": "Incorrect sequence. The sentences are linked by object and pronoun references that dictate a different flow.",
          "isCorrect": false
        },
        {
          "text": "(c) SQPR",
          "rationale": "Incorrect sequence. Sentence S follows Q, and R must follow P for logical coherence.",
          "isCorrect": false
        },
        {
          "text": "(d) QSPR",
          "rationale": "The proper sequence is QSPR. S1 establishes the topic; Q specifies the contents ('books, resources'); S follows Q because 'these resources' refers back to Q. P introduces the users ('Students and researchers'); [cite_start]R describes the visitors' environment, fitting naturally after P. S6 provides the conclusion. [cite: 20, 21, 25, 26, 30, 31, 33]",
          "isCorrect": true
        }
      ],
      [cite_start]"hint": "Start by identifying the sentence that expands on the definition given in S1 (the contents of a library). [cite: 20]"
    },
    // --- SNAP 2023 (Analytical & Logical Reasoning) ---
    {
      "questionNumber": 2,
      "question": "Ravi is the son of Aman's father's sister. Sahil is the son of Divya who is the mother of Gaurav and grandmother of Aman. Ashok is the father of Tanya and grandfather of Ravi. Divya is the wife of Ashok. How is Ravi related to Divya?",
      "imageUrl": "",
      "answerOptions": [
        {
          "text": "Nephew",
          [cite_start]"rationale": "Ravi's generation is the grandchild generation relative to Divya, not the child generation (nephew). [cite: 5957]",
          "isCorrect": false
        },
        {
          "text": "Son",
          [cite_start]"rationale": "Ravi's generation is the grandchild generation relative to Divya. [cite: 5957]",
          "isCorrect": false
        },
        {
          "text": "Grandson",
          "rationale": "Divya is the wife of Ashok, who is Ravi's grandfather. [cite_start]Therefore, Divya is Ravi's grandmother, making **Ravi her grandson** (as he is male). [cite: 5950, 5951, 5955, 5957]",
          "isCorrect": true
        },
        {
          "text": "Father-in-law",
          "rationale": "Incorrect generation and gender relationship. [cite_start]Ravi is a grandchild relative to Divya. [cite: 5957]",
          "isCorrect": false
        }
      ],
      [cite_start]"hint": "Identify the common grandparents (Ashok and Divya) to establish the generation gap between Divya and Ravi. [cite: 5950, 5951]"
    },
    // --- SNAP 2022 (Quantitative, DI and DS) ---
    {
      "questionNumber": 3,
      "question": "A, B and C can do a piece of work in 20, 30 and 60 days respectively. In how many days can A do the work if he is assisted by B and C on every third day?",
      "imageUrl": null,
      "answerOptions": [
        {
          "text": "12 days",
          "rationale": "Incorrect calculation. This assumes a constant increase in rate which is not the case in a periodic assistance problem.",
          "isCorrect": false
        },
        {
          "text": "15 days",
          "rationale": "The daily work rates are $A=1/20$, $B=1/30$, $C=1/60$. The work done in one 3-day cycle is: Day 1: $1/20$. Day 2: $1/20$. Day 3: $(1/20 + 1/30 + 1/60) = 6/60 = 1/10$. Total work in 3 days: $1/20 + 1/20 + 1/10 = 12/60 = 1/5$. Since 1/5 of the work is done in 3 days, the full work (1) will be completed in $5 \\times 3 = 15$ days.",
          "isCorrect": true
        },
        {
          "text": "16 days",
          "rationale": "This time suggests a remainder in work after the fourth 3-day cycle, but the calculation shows the work is completed exactly on the 15th day.",
          "isCorrect": false
        },
        {
          "text": "18 days",
          "rationale": "Incorrect calculation. This would be the time if only A was working every day and B/C were assisting less often.",
          "isCorrect": false
        }
      ],
      [cite_start]"hint": "Calculate the work done in a single 3-day cycle (Day 1: A, Day 2: A, Day 3: A+B+C) and scale to the total work. [cite: 6404, 6407]"
    },
    // --- SNAP 2021 (Quantitative, DI and DS) ---
    {
      "questionNumber": 4,
      "question": "The difference between two numbers is 1365. When the larger is divided by the smaller, the quotient is 6 and the remainder is 15. What is the smaller number?",
      "imageUrl": null,
      "answerOptions": [
        {
          "text": "240",
          "rationale": "Incorrect. This number does not satisfy the division algorithm condition ($L = 6s + 15$).",
          "isCorrect": false
        },
        {
          "text": "360",
          "rationale": "Incorrect. This number leads to a difference other than 1365.",
          "isCorrect": false
        },
        {
          "text": "270",
          "rationale": "Let $L$ be the larger number and $s$ be the smaller number. We have two equations: 1) $L - s = 1365$. 2) $L = 6s + 15$. [cite_start]Substitute (2) into (1): $(6s + 15) - s = 1365 \\Rightarrow 5s + 15 = 1365 \\Rightarrow 5s = 1350 \\Rightarrow s = 270$. [cite: 2950, 2951, 2954, 2955, 2956]",
          "isCorrect": true
        },
        {
          "text": "295",
          "rationale": "Incorrect. This number does not satisfy the difference equation ($L - s = 1365$).",
          "isCorrect": false
        }
      ],
      [cite_start]"hint": "Use the division algorithm ($L = qs + r$) to express the larger number in terms of the smaller one, and then substitute this into the difference equation. [cite: 2951]"
    },
    // --- SNAP 2020 (General English) ---
    {
      "questionNumber": 5,
      "question": "Identify figure of speech in the following sentence: 'I wandered lonely as a cloud'",
      "imageUrl": null,
      "answerOptions": [
        {
          "text": "Simile",
          "rationale": "A simile is a figure of speech that directly compares two unlike things using the words 'like' or 'as'. [cite_start]The phrase uses 'as a cloud' to compare the speaker's wandering to that of a cloud, confirming it as a simile. [cite: 4052, 4053, 4054]",
          "isCorrect": true
        },
        {
          "text": "Personification",
          "rationale": "Personification attributes human qualities to non-human things. [cite_start]While the cloud 'wanders,' the primary device here is the direct comparison using 'as.' [cite: 4053]",
          "isCorrect": false
        },
        {
          "text": "Onomatopoeia",
          "rationale": "Onomatopoeia refers to words that imitate sounds (e.g., buzz, hiss). This is unrelated to the comparison in the sentence.",
          "isCorrect": false
        },
        {
          "text": "Hyperbole",
          "rationale": "Hyperbole is extreme exaggeration for emphasis. This sentence is a comparison, not an exaggeration.",
          "isCorrect": false
        }
      ],
      [cite_start]"hint": "Look for comparison words like 'like' or 'as'. [cite: 4056, 4057]"
    }
  ]
}
