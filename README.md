# Diachronic Thai Corpus Study (AntConc)

A collaborative diachronic corpus linguistics study examining the grammaticalization of the Thai verb **ว่า** (*waa*) from lexical/quotative uses to complementizer/clause-linking functions using **AntConc**

## Contributors & Scope
* **Collaborators:** Jasmine Kanokwuttiphan & Awitra Jaruariyanon (50/50 contribution split)
* **Corpus Scope:** `my_corpus` (55 historical text files; 781,008 tokens), analyzed across periods with N-Gram regex queries (`\w+ ว่า`, `ว่า+ \w`), Collocates, and KWIC concordance inspection.

## Data & Ethics Note
The historical text corpus used in this study was provided for academic coursework and is **not included** in this repository to respect source and privacy constraints. Only the workflow documentation, summary findings, and selected non-sensitive visuals are shared here.

## Key Observations (N-Gram Analysis)
* **Preceding contexts (`\w+ ว่า`):** Frequent patterns include speech/reporting and cognition verbs or framing expressions (reproach) such as *เรียกว่า*, *จึ่งว่า*, *จึงว่า*, *ได้ว่า*, *ถามว่า*, *เขาว่ารู้ว่า*, and *เห็นว่า*, pointing to verb-complement/quotative environments.
* **Following contexts (`ว่า+ \w`):** Frequent patterns include modal/aspectual and clause-building markers (complementizer) such as *ว่าอะไร*, *ว่ารีบ*, *ว่าดังนี้*, *ว่าไซร้*, *ว่าด้วย*, and *ว่าการ*, reflecting embedded clauses and grammaticalized framing.
* **Scope Note:** These observations reflect surface 2-gram frequencies across the 55-file coursework corpus (`my_corpus`, 781,008 tokens) rather than full syntactic disambiguation or normalized diachronic rates.

## Repository Structure
```text
diachronic-thai-corpus-study/
├── images/
│   ├── ngram_before_waa.png
│   ├── ngram_after_waa.png
└── README.md
```
## Visual Outputs
![N-Gram Before ว่า](images/ngram_before_waa.png)
![N-Gram After ว่า](images/ngram_after_waa.png)
*(N-Gram queries from the shared coursework corpus; KWIC inspection of Wat Si Chum was conducted separately by the collaborator.)*
