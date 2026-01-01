\# Claim Extractor Agent – Questions \& Answers



---



\## Question 1  

\*\*What are the exact inputs to the Claim Extractor agent?\*\*



\### Answer  



\- raw brand text  

\- disclaimers  



---



\## Question 2  

\*\*How does the agent decide whether something is a claim vs non-claim text?\*\*



\### Answer  



```mermaid

flowchart TD

&nbsp;   Start\[Raw Brand Text Input] --> Phase1\[Phase 1: Text Parsing<br/><br/>Tokenize: split into sentences<br/>identify parts of speech<br/>extract product/ingredient entities]

&nbsp;   

&nbsp;   Phase1 --> Phase2\[Phase 2: Structure Analysis<br/><br/>Check: subject + predicate present?<br/>Identify: verb type action/state<br/>Extract: object product property/benefit]

&nbsp;   

&nbsp;   Phase2 --> HasStructure{Has subject +<br/>predicate structure?}

&nbsp;   

&nbsp;   HasStructure -->|No structure| NonClaim\[Output: NON-CLAIM<br/><br/>classification: non-claim<br/>reason: no\_assertion\_structure<br/>Skip further processing]

&nbsp;   

&nbsp;   HasStructure -->|Yes - structure present| Phase3\[Phase 3: Product Reference Check<br/><br/>Validate: references product/brand?<br/>Check: about product properties?<br/>Verify: not just instructions]

&nbsp;   

&nbsp;   Phase3 --> AboutProduct{Makes assertion<br/>about product?}

&nbsp;   

&nbsp;   AboutProduct -->|No - Procedural only<br/>apply to skin, shake well| NonClaim

&nbsp;   

&nbsp;   AboutProduct -->|No - Pure metadata<br/>50ml bottle, blue cap| NonClaim

&nbsp;   

&nbsp;   AboutProduct -->|Yes - Product property/benefit| Phase4\[Phase 4: Assertion Type Classification<br/><br/>Match patterns: definite/hedged/vague<br/>Check: verifiable vs subjective<br/>Identify: assertion strength markers]

&nbsp;   

&nbsp;   Phase4 --> CheckType{Type of<br/>assertion?}

&nbsp;   

&nbsp;   CheckType -->|Definite assertion<br/>contains, is, includes| Claim\[Output: CLAIM<br/><br/>classification: claim<br/>type: definite\_assertion<br/>Proceed to strength classification]

&nbsp;   

&nbsp;   CheckType -->|Hedged assertion<br/>helps, may, supports| Claim

&nbsp;   

&nbsp;   CheckType -->|Vague assertion<br/>feels, looks, amazing| WeakClaim\[Output: CLAIM - WEAK<br/><br/>classification: claim<br/>type: vague\_assertion<br/>flags: subjective, vague]

&nbsp;   

&nbsp;   CheckType -->|Unclear/Contradictory<br/>multiple interpretations| Ambiguous\[Output: AMBIGUOUS<br/><br/>classification: ambiguous<br/>reason: unclear\_assertion<br/>requires\_clarification: true]

&nbsp;   

&nbsp;   Claim --> End\[Continue to Strength Classification]

&nbsp;   WeakClaim --> End

&nbsp;   Ambiguous --> End

&nbsp;   NonClaim --> End\[Processing Complete]

&nbsp;   

&nbsp;   style Start fill:#e1f5ff

&nbsp;   style Phase1 fill:#bbdefb

&nbsp;   style Phase2 fill:#90caf9

&nbsp;   style Phase3 fill:#64b5f6

&nbsp;   style Phase4 fill:#42a5f5

&nbsp;   style NonClaim fill:#ffccbc

&nbsp;   style Claim fill:#c8e6c9

&nbsp;   style WeakClaim fill:#fff9c4

&nbsp;   style Ambiguous fill:#ffe082

&nbsp;   style End fill:#e3f2fd






flowchart TD

&nbsp;   Start\[Extracted Claim Text] --> Phase1\[Phase 1: Feature Extraction<br/><br/>POS tagging: identify verbs, modifiers<br/>Regex: capture quantifiers, percentages<br/>Dictionary lookup: ingredient/term lists<br/>Output: linguistic\_markers array]

&nbsp;   

&nbsp;   Phase1 --> Phase2\[Phase 2: Pattern Matching<br/><br/>Load: predefined strength pattern library<br/>Match: markers against patterns<br/>Count: matches per category strong/moderate/weak<br/>Generate: match\_report]

&nbsp;   

&nbsp;   Phase2 --> Phase3\[Phase 3: Conflict Detection<br/><br/>Analyze: match\_report<br/>Check: multiple strength patterns present?<br/>Validate: conflicting signals]

&nbsp;   

&nbsp;   Phase3 --> Conflict{Conflict detected?}

&nbsp;   

&nbsp;   Conflict -->|Yes - Multiple patterns| Phase4A\[Phase 4A: Handle Ambiguity<br/><br/>Mark: classification = ambiguous<br/>Set: strength = null<br/>Set: confidence = 0.0<br/>Flag: requires\_human\_review]

&nbsp;   

&nbsp;   Conflict -->|No - Clear signal| Phase4B\[Phase 4B: Strength Classification<br/><br/>Check patterns in priority order:<br/>1. STRONG patterns first<br/>2. MODERATE patterns second<br/>3. WEAK patterns third]

&nbsp;   

&nbsp;   Phase4B --> CheckStrong{Strong patterns<br/>matched?<br/><br/>is, contains, quantifiers<br/>verifiable ingredients}

&nbsp;   

&nbsp;   CheckStrong -->|Yes| Phase5A\[Phase 5A: Assign STRONG<br/><br/>Set: strength = strong<br/>Set: confidence = 0.8-1.0<br/>Flag: high\_certainty]

&nbsp;   

&nbsp;   CheckStrong -->|No| CheckMod{Moderate patterns<br/>matched?<br/><br/>helps, may, supports<br/>conditional phrases}

&nbsp;   

&nbsp;   CheckMod -->|Yes| Phase5B\[Phase 5B: Assign MODERATE<br/><br/>Set: strength = moderate<br/>Set: confidence = 0.5-0.7<br/>Flag: qualified\_claim]

&nbsp;   

&nbsp;   CheckMod -->|No| CheckWeak{Weak patterns<br/>matched?<br/><br/>feels, looks, amazing<br/>subjective terms}

&nbsp;   

&nbsp;   CheckWeak -->|Yes| Phase5C\[Phase 5C: Assign WEAK<br/><br/>Set: strength = weak<br/>Set: confidence = 0.2-0.4<br/>Flag: subjective, vague]

&nbsp;   

&nbsp;   CheckWeak -->|No pattern match| Phase5D\[Phase 5D: Default to WEAK<br/><br/>Conservative fallback<br/>Set: strength = weak<br/>Set: confidence = 0.1<br/>Flag: no\_clear\_pattern]

&nbsp;   

&nbsp;   Phase4A --> Phase6\[Phase 6: Create Classification Object<br/><br/>Build: complete strength object<br/>Include: strength, confidence, flags<br/>Add: matched\_patterns metadata<br/>Attach: reasoning trace]

&nbsp;   

&nbsp;   Phase5A --> Phase6

&nbsp;   Phase5B --> Phase6

&nbsp;   Phase5C --> Phase6

&nbsp;   Phase5D --> Phase6

&nbsp;   

&nbsp;   Phase6 --> Phase7\[Phase 7: Validation \& Output<br/><br/>Verify: all required fields present<br/>Validate: confidence in valid range<br/>Log: classification decision<br/>Return: final classification object]

&nbsp;   

&nbsp;   Phase7 --> End\[Output: Classified Claim<br/><br/>strength + confidence + flags<br/>Ready for canonical object creation]

&nbsp;   

&nbsp;   style Start fill:#e1f5ff

&nbsp;   style Phase1 fill:#bbdefb

&nbsp;   style Phase2 fill:#90caf9

&nbsp;   style Phase3 fill:#64b5f6

&nbsp;   style Phase4A fill:#ffccbc

&nbsp;   style Phase5A fill:#c8e6c9

&nbsp;   style Phase5B fill:#a5d6a7

&nbsp;   style Phase5C fill:#fff9c4

&nbsp;   style Phase5D fill:#fff59d

&nbsp;   style End fill:#c8e6c9







flowchart TD

&nbsp;   Start\[Vague/Marketing Text Input] --> Phase1\[Phase 1: Text Analysis \& Parsing<br/><br/>Tokenize: split into sentences/words<br/>Identify: product assertions<br/>Flag: marketing words amazing, revolutionary<br/>Flag: subjective terms feels, looks<br/>Output: parsed\_text\_structure]

&nbsp;   

&nbsp;   Phase1 --> Phase2\[Phase 2: Assertion Detection<br/><br/>Pattern match: product + verb + property<br/>Check: assertion structure present?<br/>Classify: pure marketing vs assertion<br/>Output: assertion\_detection\_report]

&nbsp;   

&nbsp;   Phase2 --> Check{Assertion present?}

&nbsp;   

&nbsp;   Check -->|No - Pure marketing only<br/>revolutionary formula| Phase3A\[Phase 3A: Refusal Path - No Assertion<br/><br/>Mark: classification = refused<br/>Set: refusal\_reason = no\_specific\_assertion<br/>Set: scope = prohibited<br/>Set: can\_salvage = true]

&nbsp;   

&nbsp;   Check -->|Yes - Assertion detected| Phase3B\[Phase 3B: Verifiability Check<br/><br/>Analyze: can claim be verified from text?<br/>Check: requires external evidence?<br/>Validate: against input documents only]

&nbsp;   

&nbsp;   Phase3B --> Verify{Verifiable from<br/>text alone?}

&nbsp;   

&nbsp;   Verify -->|No - External proof needed<br/>clinically proven| Phase4A\[Phase 4A: Refusal Path - External Context<br/><br/>Mark: classification = refused<br/>Set: refusal\_reason = requires\_external\_context<br/>Set: scope = prohibited<br/>Set: can\_salvage = true<br/>Suggest: provide supporting evidence]

&nbsp;   

&nbsp;   Verify -->|Yes - Vague but verifiable<br/>feels softer| Phase4B\[Phase 4B: Weak Extraction Path<br/><br/>Extract: vague assertion<br/>Set: strength = weak<br/>Set: confidence = 0.1-0.3<br/>Add flags: vague, subjective<br/>Set: scope = internal\_only]

&nbsp;   

&nbsp;   Check -->|Yes - Clear + marketing wrapper<br/>amazing formula with vitamin C| Phase3C\[Phase 3C: Marketing Cleanup<br/><br/>Strip: marketing superlatives<br/>Remove: amazing, revolutionary, breakthrough<br/>Preserve: core assertion with vitamin C<br/>Keep: hedges helps, may, supports]

&nbsp;   

&nbsp;   Phase3C --> Phase4C\[Phase 4C: Core Claim Classification<br/><br/>Apply: standard strength rules<br/>Classify: stripped claim text<br/>Tag: original marketing context<br/>Generate: classification\_result]

&nbsp;   

&nbsp;   Phase4C --> Phase5C\[Phase 5C: Flagged Extraction Path<br/><br/>Extract: cleaned core claim<br/>Set: strength = based on core analysis<br/>Add flags: marketing\_language<br/>Set: scope = requires\_disclaimer<br/>Note: extracted from marketing text]

&nbsp;   

&nbsp;   Phase3A --> Phase6\[Phase 6: Create Output Object<br/><br/>Build: complete JSON structure<br/>Include: classification, strength, flags<br/>Add: refusal\_reason if refused<br/>Add: scope restrictions<br/>Attach: provenance metadata]

&nbsp;   

&nbsp;   Phase4A --> Phase6

&nbsp;   Phase4B --> Phase6

&nbsp;   Phase5C --> Phase6

&nbsp;   

&nbsp;   Phase6 --> Phase7\[Phase 7: Validation \& Quality Check<br/><br/>Verify: all required fields present<br/>Validate: scope correctly set<br/>Check: confidence in valid range<br/>Ensure: refusal\_reason present if refused]

&nbsp;   

&nbsp;   Phase7 --> Phase8\[Phase 8: Logging \& Metrics<br/><br/>Store: original text + classification<br/>Log: decision reasoning<br/>Track: refusal rate metrics<br/>Calculate: percentage of refused claims]

&nbsp;   

&nbsp;   Phase8 --> Alert{Refusal rate<br/>over 30%?}

&nbsp;   

&nbsp;   Alert -->|Yes| Phase9A\[Phase 9A: Alert Workflow<br/><br/>Trigger: high refusal rate alert<br/>Notify: content team<br/>Action: review source material quality<br/>Suggest: provide more specific content]

&nbsp;   

&nbsp;   Alert -->|No| Phase9B\[Phase 9B: Standard Output<br/><br/>Return: final JSON object<br/>Ready: for canonical object creation<br/>Enable: downstream consumption]

&nbsp;   

&nbsp;   Phase9A --> End\[Processing Complete<br/><br/>Output delivered + alert sent]

&nbsp;   Phase9B --> End

&nbsp;   

&nbsp;   style Start fill:#ffe1e1

&nbsp;   style Phase1 fill:#bbdefb

&nbsp;   style Phase2 fill:#90caf9

&nbsp;   style Phase3A fill:#ffccbc

&nbsp;   style Phase4A fill:#ffccbc

&nbsp;   style Phase4B fill:#fff9c4

&nbsp;   style Phase5C fill:#c8e6c9

&nbsp;   style Phase6 fill:#e3f2fd

&nbsp;   style End fill:#4caf50







