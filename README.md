# Property-Based Testing Bibliography

This bibliography aims to cover the literature on _property-based testing_ (PBT) à la [Haskell QuickCheck](https://doi.org/10.1145/351240.351266)       
(inspired by Jeremy Yallop's [algebraic effects bibliography](https://github.com/yallop/effects-bibliography) & Sam Hobin-Hochstadt's [gradual typing bibliography](https://github.com/samth/gradual-typing-bib)).       

Pull requests welcome! Note: end a line with two spaces to force a line break.         

[![Build Status](https://github.com/ngernest/pbt-bibliography/actions/workflows/links.yml/badge.svg)](https://github.com/ngernest/pbt-bibliography/actions/workflows/links.yml)

**Contents**:
- [Papers](#papers)
- [Dissertations](#dissertations)
- [Books](#books)

***

## Papers

### 2027
* **Abstract architecture catches concrete bugs: lightweight checking of page table synchronisation** (EuroSys 2027)                   
  Ben Simner, Thomas Fourier, Yeji Han, David Kaloper Meršinjak, Thibaut Pérami, Peter Sewell, Jean Pichon-Pharabod                  
  ([pdf](https://www.cl.cam.ac.uk/~pes20/2027-EuroSys-casemate.pdf))                

* **Property-Based Testing in Intro CS: A Feasibility Study** (SIGCSE TS 2027)             
  Xiaorui Liu, Jeffrey Tao, Harrison Goldstein, Benjamin C. Pierce, Andrew Head             
  ([url](https://2027.sigcse-ts.acm.org/details/sigcse-ts-2027-Papers-1/144/Property-Based-Testing-in-Intro-CS-A-Feasibility-Study))             

* **Agentic Proof and Property-Based Testing via Property-Templates in Data-Intensive Computing** (ICSE 2027)             
  Seongmin Lee, Yaoxuan Wu, Miryung Kim             
  ([arXiv](https://arxiv.org/abs/2607.09072))             

* **Ephyra: A Property-Based Testing Framework for the LLM Era** (FPBT 2027)             
  Alperen Keles             
  ([arXiv](https://arxiv.org/abs/2611.23282))             

* **Explore and Enumerate: Deterministic Property-Based Testing for CI/CD** (FPBT 2027)             
  Enrico Magnago, Gustavo Petri, Nouraldin Jaber             

* **Generating Well-Typed Strata Programs, Correctly (Experience Report)** (FPBT 2027)             
  Ernest Ng, Joshua M. Cohen, Michael Hicks             
  ([pdf](https://ngernest.github.io/pdfs/fpbt27_strata_generators_paper.pdf))             

* **Hegel: Universal Property-Based Testing** (FPBT 2027)             
  Ethan Chou, David R. MacIver, Liam DeVoe, River Keefer, Lorenz Bauer, Esau Rodriguez             

* **Making Generator Coverage Explicit** (FPBT 2027)             
  Zhe Zhou, Benjamin Delaware, Suresh Jagannathan             

* **Quick-checking Markov Chain Monte Carlo with Knowledge Compilation** (FPBT 2027)             
  Sam Stites, Steven Holtzen             

* **Test, Check, Verify: Contracts as a Unified Interface** (FPBT 2027)             
  Cameron Moy             

* **The Typed Choice Sequence as a Foundation for Property-based Testing** (FPBT 2027)              
  Liam DeVoe, Zac Hatfield-Dodds, Jonathan Bell      
  ([pdf](https://tybug.dev/static/typed_choice_sequence.pdf))                

### 2026

* **Foundational Multi-Modal Program Verifiers** (POPL 2026)            
  Vladimir Gladshtein, George Pîrlea, Qiyuan Zhao, Vitaly Kurin, Ilya Sergey          
  ([pdf](https://verse-lab.github.io/papers/loom-preprint.pdf))      

* **Scaling Automated Database System Testing** (ASPLOS 2026)          
  Suyang Zhong, Manuel Rigger       
  ([pdf](https://suyang.zone/assets/pdf/scaling.pdf))             

* **Feedback-guided Adaptive Testing of Distributed Systems Designs** (NSDI 2026)            
  Ao Li, Ankush Desai, Rohan Padhye          
  ([pdf](https://rohan.padhye.org/files/fest-nsdi26.pdf))

* **Eywa: Automating Model Based Testing using LLMs** (NSDI 2026)          
  Rajdeep Mondal, Rathin Singha, Todd Millstein, George Varghese, Ryan Beckett, Siva Kesava Reddy Kakarla                           
  ([pdf](https://www.usenix.org/system/files/nsdi26-mondal.pdf))

* **Etna: An Evaluation Platform for Property-Based Testing** (JFP 2026, initially appeared at ICFP 2023)         
  Alperen Keles, Jessica Shi, Nikhil Kamath, Tin Nam Liu, Ceren Mert, Harrison Goldstein, Benjamin C. Pierce, Leonidas Lampropoulos                       
  ([arXiv](https://arxiv.org/abs/2603.27002))           

* **The Search for Constrained Random Generators** (PLDI 2026)                     
  Harrison Goldstein, Hila Peleg, Cassia Torczon, Daniel Sainati, Leonidas Lampropoulos, Benjamin C. Pierce              
  ([pdf](https://lemonidas.github.io/pdf/Palamedes.pdf))        

* **Code-Specify-Test-Debug-Prove: Flexibly Integrating Separation Logic Specification into Conventional Workflows** (PLDI 2026)                                 
  Zain K Aamer*, Rini Banerjee*, Hiroyuki Katsura*, David Kaloper-Meršinjak*, Dimitrios J. Economou, Kayvan Memarian, Dhruv Makwana, Neel Krishnaswami, Benjamin C. Pierce, Christopher Pulte, Peter Sewell          
  ([pdf](https://www.cl.cam.ac.uk/~pes20/pldi2026-paper155-supplementary.pdf))

* **Trace-Guided Synthesis of Effectful Test Generators** (PLDI 2026)                  
  Zhe Zhou, Ankush Desai, Benjamin Delaware, Suresh Jagannathan                 
  ([arXiv](https://arxiv.org/abs/2604.04345))

* **High Fidelity Models for Large Scale Stateful Services (Operational Systems)** (OSDI 2026)               
  Nouraldin Jaber, Dongyun Jin, Bernhard Kragl, Enrico Magnago, Gustavo Petri, Thorsten Tarrach, Serdar Tasiran               
  ([pdf](https://www.usenix.org/system/files/osdi26-jaber.pdf))                 

* **DIRT: Database-Integrated Random Testing** (DBTest 2026)          
  Alperen Keles, Ethan Chou, Harrison Goldstein, Leonidas Lampropoulos                
  ([arXiv](https://arxiv.org/abs/2604.16373))           

* **Enter, Exit, Page Fault, Leak: Testing Isolation Boundaries for Microarchitectural Leaks** (IEEE S&P 2026)                 
  Oleksii Oleksenko, Flavien Solt, Cédric Fournet, Jana Hofmann, Boris Köpf, Stavros Volos              
  ([pdf](https://arxiv.org/pdf/2507.06039))            

* **ARGUZZ: Testing zkVMs for Soundness and Completeness Bugs** (USENIX Security 2026)        
  Christoph Hochrainer, Valentin Wüstholz , Maria Christakis         
  ([pdf](https://mariachris.github.io/Pubs/SECURITY-2026.pdf))        

* **Programmable Property-Based Testing** (ICFP 2026)                         
  Alperen Keles, Justine Frank, Ceren Mert, Harrison Goldstein, Leonidas Lampropoulos              
  ([arXiv](https://arxiv.org/abs/2602.18545)) 

* **Compositional Generator Equivalence** (ICFP 2026)              
  Anthony Vandikas, Kiarash Sotoudeh, Marsha Chechik              
  ([arXiv](https://arxiv.org/abs/2606.22616))

* **QuickChecking Convergence of Rewriting Systems (Functional Pearl)** (ICFP 2026)                           
  Koen Claessen          
  ([doi](https://dl.acm.org/doi/10.1145/3828678))                 

* **Evaluating Shrinking (Experience Report)** (Haskell 2026)            
  Alperen Keles, George Miao, Leonidas Lampropoulos              
  ([pdf](https://alperenkeles.com/documents/evaluating-shrinking.pdf))             

* **Fail Faster: Staging and Fast Randomness for High-Performance PBT** (OOPSLA 2026)                                              
  Cynthia Richey*, Joseph W. Cutler*, Harrison Goldstein, Benjamin C. Pierce           
  ([arXiv](https://arxiv.org/abs/2503.19797))            

* **Metamorphic Testing for Infrastructure-as-Code Engines** (OOPSLA 2026)            
  David Spielmann, George Zakhour, Dominik Arnold, Matteo Biagiola, Roland Meier, Guido Salvaneschi         
  ([pdf](https://programming-group.com/assets/pdf/papers/2026_Metamorphic-Testing-for-IaC-Engines.pdf)) 

* **Testing Theorems, Fully Automatically** (OOPSLA 2026)              
  Segev Elazar Mittelman, Harrison Goldstein, Leonidas Lampropoulos                 
  ([pdf](https://lemonidas.github.io/pdf/TestingTheorems.pdf))               

* **Random Testing via Runtime Abstract Interpretation** (OOPSLA 2026)             
  Zain K Aamer, Benjamin C. Pierce           
  ([pdf](https://zain-k-aamer.com/papers/lucas.pdf))

* **Property-Based Testing of Separation Logic Specifications** (SPLASH/ISSTA 2026 Doctoral Symposium)               
  Zain K Aamer            
  ([doi](https://dl.acm.org/doi/10.1145/3837729.3842144))                     

* **Validating a Production Cloud Object Store with Lightweight Formal Methods** (SOSP 2026)                    
  Rajeev Joshi, Bernhard Kragl, Vimuth Fernando, Sarek Skotam, Jake Wires, Matthew Russo, Colin Walker              
  ([doi](https://doi.org/10.1145/3830418.3843899))               

* **PropCov: Effective Coverage Reporting for Property-Based Testing** (ISSTA 2026)             
  Jesse Coultas, Joseph Wiseman, Luís Pina             
  ([pdf](https://www.luispina.me/pdfs/coultas26propcov.pdf))

* **Predicate-Guided Synthesis of Input Generators via Gentoo** (ASE 2026)                                  
  Vasudev Vikram, Rohan Padhye         
  ([arXiv](https://arxiv.org/abs/2604.01442v1))

* **Test Your Polymorphic Functions with Boolean Values** (FLOPS 2026)            
  Akimasa Morihata          
  ([doi](https://doi.org/10.1007/978-981-92-0184-6_12))        

* **What's in a specification?: Exploring Student Conceptions of Formal Specifications** (PLATEAU 2026)               
  Harrison Goldstein, Cameron Moy, Daniel Patterson            
  ([pdf](https://kilthub.cmu.edu/articles/conference_contribution/What_s_in_a_specification_Exploring_Student_Conceptions_of_Formal_Specifications/31816747?file=63382380))      

* **Aporia: Asking Questions to Elicit User Decisions** (PLATEAU 2026)                
  Saketh Kasibatla, Sorin Lerner, Hila Peleg, Benjamin Pierce, Harrison Goldstein

* **Ariadne: Automatically Tuning Generator Weights Using Dynamic Sampling** (POPL 2026 SRC)        
  Francille Zhuang    

* **Coverage Types Modulo Equivalences** (ICFP 2026 SRC)         
  Aaryan Prakash, Benjamin Delaware      

* **Testing Incomplete Programs in OCaml** (ML Family Workshop 2026)          
  Pablo Benario Figueroa, Eric Tanter              

* **QuickerChick** (ICFP 2026 SRC)                 
  Ivan Mladenov, Alperen Keles, Leonidas Lampropoulos                
  ([arXiv](https://arxiv.org/abs/2609.16079))           

* **Generating Property-Based Tests for Web Applications** (OOPSLA 2026 SRC)                    
  Savitha Ravi      
  ([doi](https://doi.org/10.1145/3837729.3839567))         

* **SPINACH: Inferring Properties of Web Applications for Property-Based Testing** (SpecOps 2026)                  
  Savitha Ravi, Michael Coblenz          
  ([doi](https://doi.org/10.1145/3842652.3843198))      

* **A Declarative Framework for Hand-Crafted Mutation Analysis and Management**                  
  Alperen Keles            
  ([arXiv](https://arxiv.org/abs/2603.07065))

* **Just-in-Time Catching Test Generation at Meta**          
  Matthew Becker, Yifei Chen, Nicholas Cochran, Pouyan Ghasemi, Abhishek Gulati, Mark Harman, Zachary Haluza, Mehrdad Honarkhah, Herve Robert, Jiacheng Liu, Weini Liu, Sreeja Thummala, Xiaoning Yang, Rui Xin, Sophie Zeng           
  ([arXiv](https://arxiv.org/abs/2601.22832))

* **PBT-Bench: Benchmarking AI Agents on Property-Based Testing**              
  Lucas Jing, Xinqi Wang, Liao Zhang, Simon S. Du               
  ([arXiv](https://arxiv.org/abs/2605.15229))

* **Complexity Theory of Randomized Testing**                        
  Pingshi Yu, Chengsong Tan, Nicolas Wu, Alastair Donaldson                     
  ([arXiv](https://arxiv.org/abs/2607.11811))                                 

* **Automatic Generation of Generators for Property-Based Testing with Inverse Interpretation** (RC 2026)             
  Joachim Tilsted Kristensen, Triera Gashi, Michael Kirkedal Thomsen             
  ([doi](https://doi.org/10.1007/978-3-032-30839-9_15))             

* **Tensor Algebraic Property Skeletons: Amplifying Property-Based Testing for AI Compilers**              
  Yuxin Qiu, Ben Limpanukorn, Seongmin Lee, Jiyuan Wang, Qian Zhang, Miryung Kim              
  ([arXiv](https://arxiv.org/abs/2606.06747))             

* **Random Generation of Small Quantitative Automata for Algorithm Debugging** (TASE 2026)             
  Mikael Bisgaard Dahlsen-Jensen, Jaco van de Pol             
  ([doi](https://doi.org/10.1007/978-3-032-30693-7_13))             

* **QuCheck: A Property-based Testing Framework for Quantum Programs in Qiskit** (TQC 2026)             
  Gabriel Pontolillo, Mohammad Reza Mousavi, Marek Grzesiuk             
  ([doi](https://doi.org/10.1145/3815169))             

* **Beyond Superficial Tests: Adversarial Refinement for Reliable Property-Based Testing** (ACL Findings 2026)             
  Xiao Li, Runlin Liu, Zhe Zhang, Xiang Gao, Hailong Sun             
  ([doi](https://doi.org/10.18653/v1/2026.findings-acl.683))             

* **Operationalizing Property-Based Testing for Data-Intensive Scalable Computing Systems**             
  Yaoxuan Wu, Ingrid Lee, Ahmad Humayun, Muhammad Ali Gulzar, Miryung Kim             
  ([arXiv](https://arxiv.org/abs/2606.11132))             

* **From Natural Language to Executable Properties for Property-based Testing of Mobile Apps**             
  Yiheng Xiong, Ting Su, Jingling Sun, Jue Wang, Qin Li, Geguang Pu, Zhendong Su             
  ([arXiv](https://arxiv.org/abs/2603.21263))             

* **PGS: Effective LLM Code Refinement via Property-Oriented and Structurally Minimal Feedback** (ICML 2026)             
  Lehan He, Zeren Chen, Zhe Zhang, Xiang Gao, Lu Sheng             
  ([url](https://openreview.net/forum?id=6xeSRifGeL))             

* **Certified Program Synthesis with a Multi-Modal Verifier** (ASE 2026)                                
  Yueyang Feng, Dipesh Kafle, Vladimir Gladshtein, Vitaly Kurin, George Pîrlea, Qiyuan Zhao, Peter Müller, Ilya Sergey             
  ([arXiv](https://arxiv.org/abs/2604.16584))             

* **Poseidon: An LLM-Aided Property-Based Testing Framework for RDMA** (ICIC 2026)             
  Yao Liang, Yueling Zhang             
  ([doi](https://doi.org/10.1007/978-981-92-3423-3_34))             

* **Property-based testing in Python: empirical insights** (Empirical Software Engineering 2026)             
  Isadora de Oliveira, Arthur Lisboa Corgozinho, Henrique Rocha, Marco Tulio Valente             
  ([doi](https://doi.org/10.1007/s10664-026-10953-w))

* **Underpinning Property-Based Testing**             
  Ernest Ng, Segev Elazar Mittelman, Joshua M. Cohen, Katherine Hough, Michael Hicks, Harrison Goldstein                   
  ([arXiv](https://arxiv.org/abs/2611.21058v1))                  

### 2025 
* **Dynamic Verification of OCaml Software with Gospel and Ortac/QCheck-STM** (TACAS 2025)                  
  Nikolaus Huber, Naomi Spargo, Nicolas Osborne, Samuel Hym, Jan Midtgaard           
  ([doi](https://link.springer.com/chapter/10.1007/978-3-031-90660-2_1))           

* **Fulminate: Testing CN Separation-Logic Specifications in C** (POPL 2025)             
  Rini Banerjee, Kayvan Memarian, Dhruv Makwana, Christopher Pulte, Neel Krishnaswami, Peter Sewell                       
  ([pdf](https://www.cl.cam.ac.uk/~cp526/2024-cn-testing-paper.pdf))             

* **Teaching Software Specification (Experience Report)** (ICFP 2025)                  
  Cameron Moy, Daniel Patterson           
  ([pdf](https://dbp.io/pubs/2025/lsl.pdf))           

* **Tuning Random Generators: Property-Based Testing as Probabilistic Programming** (OOPSLA 2025)           
  Ryan Tjoa, Poorva Garg, Harrison Goldstein, Todd Millstein, Benjamin C. Pierce, Guy Van den Broeck             
  ([doi](https://doi.org/10.1145/3763082))                

* **We’ve Got You Covered: Type-Guided Repair of Incomplete Input Generators** (OOPSLA 2025)         
  Patrick LaFontaine, Zhe Zhou, Ashish Misra, Suresh Jagannathan, Benjamin Delaware                          
  ([doi](https://doi.org/10.1145/3763158))         

* **Validating Soundness and Completeness in Pattern-Match Coverage Analyzers** (OOPSLA 2025)         
  Cyril Flurin Moser, Thodoris Sotiropoulos, Chengyu Zhang, Zhendong Su           
  ([doi](https://doi.org/10.1145/3763171))            

* **Bennet: Randomized Specification Testing for Heap-Manipulating Programs** (OOPSLA 2025)               
  Zain K Aamer, Benjamin C. Pierce                       
  ([doi](https://doi.org/10.1145/3764115))              

* **An Empirical Evaluation of Property-Based Testing in Python** (OOPSLA 2025)         
  Savitha Ravi, Michael Coblenz           
  ([doi](https://doi.org/10.1145/3764068))

* **Incremental Certified Programming** (OOPSLA 2025)             
  Tomás Díaz, Kenji Maillard, Nicolas Tabareau, Éric Tanter          
  ([doi](https://doi.org/10.1145/3763068))

* **Synthesizing Implication Lemmas for Interactive Theorem Proving** (OOPSLA 2025)          
  Ana Brendel, Aishwarya Sivaraman, Todd Millstein           
  ([doi](https://doi.org/10.1145/3763131))

* **Lightweight Testing of Persistent Amortized Time Complexity in the Credit Monad** (Haskell 2025)             
  Anton Lorenzon          
  ([pdf](https://antonlorenzen.de/papers/creditmonad.pdf))           
  
* **Ratte: Fuzzing for Miscompilations in Multi-Level Compilers Using Composable Semantics** (ASPLOS 2025)         
  Pingshi Yu, Nicholas Wu, Alastair F. Donaldson        
  ([doi](https://doi.org/10.1145/3676641.3716270))

* **AMuLeT: Automated Design-Time Testing of Secure Speculation Countermeasures** (ASPLOS 2025)             
  Bo Fu*, Leo Tenenbaum*, David Adler, Assaf Klein, Arpit Gogia, Alaa R. Alameldeen, Marco Guarnieri, Mark Silberstein, Oleksii Oleksenko, Gururaj Saileshwar              
  ([doi](https://doi.org/10.1145/3676641.3716247))   

* **Ghost in the Android Shell: Pragmatic Test-oracle Specification of a Production Hypervisor** (SOSP 2025)           
  Kayvan Memarian, Ben Simner, David Kaloper-Meršinjak, Thibaut Pérami, Peter Sewell        
  ([pdf](https://doi.org/10.1145/3731569.3764817))                  

* **eBPF Misbehavior Detection: Fuzzing with a Specification-Based Oracle** (SOSP 2025)              
  Tao Lyu, Kumar Kartikeya Dwivedi, Thomas Bourgeat, Mathias Payer, Meng Xu, Sanidhya Kashyap                  
  ([doi](https://doi.org/10.1145/3731569.3764797))         

* **WASIT: Deep and Continuous Differential Testing of WebAssembly System Interface Implementations** (SOSP 2025)            
  Yage Hu, Wen Zhang, Botang Xiao, Qingchen Kong, Boyang Yi, Suxin Ji, Songlan Wang, Wenwen Wang          
  ([doi](https://doi.org/10.1145/3731569.3764819))                      

* **Automatically testing console I/O behavior of student submissions in Haskell** (JFP 2025)         
  Oliver Westphal, Janis Voigtländer               
  ([doi](https://doi.org/10.1017/S0956796825100075))

* **Property-Based Testing of OCaml 5’s Runtime System** (OlivierFest '25)                    
  Jan Midtgaard     
  ([pdf](https://janmidtgaard.dk/papers/Midtgaard%3AOLIVIERFEST25.pdf))     

* **The Havoc Paradox in Generator-Based Fuzzing** (ACM TOSEM 2025)                
  Ao Li, Madonna Huang, Vasudev Vikram, Caroline Lemieux, Rohan Padhye             
  ([doi](https://doi.org/10.1145/3742894))

* **Property-based Testing of Attribute Grammars** (SLE 2025)           
  José Nuno Macedo, Marcos Viera, João Saraiva          
  ([doi](https://doi.org/10.1145/3732771.3742710))

* **TerzoN: Human-in-the-Loop Software Testing with a Composite Oracle** (FSE 2025)            
  Matthew C. Davis, Amy Wei, Brad A. Myers, Joshua Sunshine      
  ([doi](https://doi.org/10.1145/3729359))

* **Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem** (NeurIPS 2025, Deep Learning for Code workshop)      
  Muhammad Maaz, Liam DeVoe, Zac Hatfield-Dodds, Nicholas Carlini         
  ([arXiv](https://arxiv.org/abs/2510.09907))

* **An Efficient and Uniform CSP Solution Generator Generator** (CP 2025)             
  Ghiles Ziat, Martin Pépin           
  ([doi](https://doi.org/10.4230/LIPIcs.CP.2025.40))             

* **PBFuzz: Agentic Directed Fuzzing for PoV Generation**             
  Haochen Zeng, Andrew Bao, Jiajun Cheng, Chengyu Song             
  ([arXiv](https://arxiv.org/abs/2512.04611))             

* **Validity-Preserving Delta Debugging via Generator Trace Reduction** (ACM TOSEM 2025)             
  Luyao Ren, Xing Zhang, Ziyue Hua, Yanyan Jiang, Xiao He, Yingfei Xiong, Tao Xie             
  ([doi](https://doi.org/10.1145/3705305))             

* **Compiler Fuzzing in Continuous Integration: A Case Study on Dafny** (ICST 2025)             
  Karnbongkot Boonriong, Stefan Zetzsche, Alastair F. Donaldson             
  ([pdf](https://www.doc.ic.ac.uk/~afd/papers/2025/ICST-Industry.pdf))             

### 2024 
* **Generating Well-Typed Terms that are not "Useless"** (POPL 2024)     
  Justine Frank, Benjamin Quiring, Leonidas Lampropoulos      
  ([doi](https://dl.acm.org/doi/10.1145/3632919))    

* **Property-Based Testing in Practice** (ICSE 2024)    
  Harrison Goldstein, Joseph W. Cutler, Daniel Dickstein, Benjamin C. Pierce, Andrew Head    
  ([doi](https://dl.acm.org/doi/10.1145/3597503.3639581))

* **Hypertesting of Programs: Theoretical Foundation and Automated Test Generation** (ICSE 2024)              
  Michele Pasqua, Mariano Ceccato, Paolo Tonella             
  ([doi](https://doi.org/10.1145/3597503.3640323))                 

* **How We Built Cedar: A Verification-Guided Approach** (FSE 2024)                     
  Craig Disselkoen, Aaron Eline, Shaobo He, Kyle Headley, Mike Hicks, Kesha Hietala, John Kastner, Anwar Mamat, Matt McCutchen, Neha Rungta, Bhakti Shah, Emina Torlak, Andrew Wells                  
  ([doi](https://doi.org/10.1145/3663529.3663854))

* **Practical Verification of System-Software Components Written in Standard C** (SOSP 2024)        
  Can Cebeci, Yonghao Zou, Diyu Zhou, George Candea, Clément Pit-Claudel        
  ([doi](https://doi.org/10.1145/3694715.3695980))         

* **IronSpec: Increasing the Reliability of Formal Specifications** (OSDI 2024)            
  Eli Goldweber, Weixin Yu, Seyed Armin Vakil Ghahani, Manos Kapritsos          
  ([pdf](https://www.usenix.org/system/files/osdi24-goldweber.pdf))

* **Rustlantis: Randomized Differential Testing of the Rust Compiler** (OOPSLA 2024)          
  Qian Wang, Ralf Jung          
  ([doi](https://doi.org/10.1145/3689780))

* **Forge: A Tool and Language for Teaching Formal Methods** (OOPSLA 2024)                  
  Tim Nelson, Ben Greenman, Siddhartha Prasad, Tristan Dyer, Ethan Bove, Qianfan Chen, Charles Cutting, Thomas Del Vecchio, Sidney LeVine, Julianne Rudner, Ben Ryjikov, Alexander Varga, Andrew Wagner, Luke West, Shriram Krishnamurthi               
  ([doi](https://doi.org/10.1145/3649833))

* **Crabtree: Rust API Test Synthesis Guided by Coverage and Type** (OOPSLA 2024)                   
  Yoshiki Takashima, Chanhee Cho, Ruben Martins, Limin Jia, Corina Pasareanu                      
  ([doi](https://doi.org/10.1145/3689733))       

* **Testing Side-channel Security of Cryptographic Implementations against Future Microarchitectures** (CCS 2024)          
  Gilles Barthe, Marcel Böhme, Sunjay Cauligi, Chitchanok Chuengsatiansup, Daniel Genkin, Marco Guarnieri, David Mateos Romero, Peter Schwabe, David Wu, Yuval Yarom            
  ([doi](https://doi.org/10.1145/3658644.3670319))     

* **Tyche: Making Sense of PBT Effectiveness** (UIST 2024)          
  Harrison Goldstein, Jeffrey Tao, Zac Hatfield-Dodds, Benjamin C. Pierce, Andrew Head     
  ([doi](https://dl.acm.org/doi/10.1145/3654777.3676407))

* **Worst-Case Input Generation for Concurrent Programs under Non-Monotone Resource Metrics** (LMCS 2024)                
  Long Pham, Jan Hoffmann          
  ([doi](https://doi.org/10.46298/lmcs-20(4:26)2024))                    

* **General and Practical Property-based Testing for Android Apps** (ASE 2024)     
  Yiheng Xiong, Ting Su, Jue Wang, Jingling Sun, Geguang Pu, Zhendong Su      
  ([doi](https://doi.org/10.1145/3691620.3694986))

* **Conceptual Mutation Testing for Student Programming Misconceptions** (Programming 2024)           
  Siddhartha Prasad, Ben Greenman, Tim Nelson, Shriram Krishnamurthi                   
  ([doi](https://doi.org/10.22152/programming-journal.org/2024/8/7))

* **Hyperfuzzing: black-box security hypertesting with a grey-box fuzzer** (Empirical Software Engineering 2024)             
  Daniel Blackwell, Ingolf Becker, David Clark           
  ([doi](https://doi.org/10.1007/s10664-024-10556-3))                 

* **Test Harness Mutilation** (ICSTW 2024)             
  Samuel Moelius     
  ([doi](https://doi.ieeecomputersociety.org/10.1109/ICSTW60967.2024.00053))                     

* **Property-Based Testing by Elaborating Proof Outlines** (TPLP 2024)         
  Dale Miller, Alberto Momigliano               
  ([doi](https://doi.org/10.1017/S1471068424000176))       

* **Type-Level Property Based Testing** (TyDe 2024)   
  Thomas Ekström Hansen, Edwin Brady    
  ([doi](https://dl.acm.org/doi/10.1145/3678000.3678206))      

* **Dependent Types to Push Corners of the Property-based Testing** (TyDe 2024)      
  Denis Buzdalov    
  ([link](https://icfp24.sigplan.org/details/tyde-2024-papers/6/Dependent-Types-to-Push-Corners-of-the-Property-based-Testing-Extended-Abstract-))   

* **Mica: Automated Differential Testing for OCaml Modules** (OCaml 2024)    
  Ernest Ng, Harrison Goldstein, Benjamin C. Pierce    
  ([arXiv](https://www.arxiv.org/abs/2408.14561))   

* **Evaluating PBT Frameworks in OCaml** (PLDI SRC 2024)       
  Nikhil Kamath     
  ([pdf](https://drive.google.com/file/d/1GeH4SOIejfeKQfLbvpaN-nKi6inxhs_g/view))          

* **Constrained generation of well-typed program**     
  Gabriel Scherer       
  ([doi](https://inria.hal.science/hal-04607309v1))

* **Can Large Language Models Write Good Property-Based Tests?**     
  Vasudev Vikram, Caroline Lemieux, Joshua Sunshine, Rohan Padhye      
  ([arXiv](https://arxiv.org/abs/2307.04346))

* **Exploring API behaviours through generated examples** (Software Quality Journal 2024)              
  Stefan Karlsson, John Hughes, Robbert Jongeling, Adnan Čaušević, Daniel Sundmark             
  ([doi](https://doi.org/10.1007/s11219-024-09668-2))             

* **Randomised Testing of the Compiler for a Verification-Aware Programming Language** (ICST 2024)              
  Alastair F. Donaldson, Dilan Sheth, Jean-Baptiste Tristan, Alex Usher             
  ([pdf](https://www.doc.ic.ac.uk/~afd/papers/2024/ICST.pdf))             


### 2023 
* **Covering All the Bases: Type-Based Verification of Test Input Generators** (PLDI 2023)     
  Zhe Zhou, Ashish Mishra, Benjamin Delaware, Suresh Jagannathan        
  ([doi](https://doi.org/10.1145/3591271))    

* **Merging Inductive Relations** (PLDI 2023)        
  Jacob Prinz, Leonidas Lampropoulos        
  ([doi](https://dl.acm.org/doi/10.1145/3591292))

* **Mostly Automated Proof Repair for Verified Libraries** (PLDI 2023)                 
  Kiran Gopinathan, Mayank Keoliya, Ilya Sergey                      
  ([doi](https://doi.org/10.1145/3591221))              

* **Reflecting on Random Generation** (ICFP 2023)    
  Harrison Goldstein, Samantha Frohlich, Meng Wang, Benjamin C. Pierce        
  ([doi](https://doi.org/10.1145/3607842))         

* **Formal Specification and Testing for Reinforcement Learning** (ICFP 2023)          
  Mahsa Varshosaz, Mohsen Ghaffari, Einar Broch Johnsen, Andrzej Wąsowski         
  ([doi](https://doi.org/10.1145/3607835))

* **Formalizing Stack Safety as a Security Property** (CSF 2023)              
  Sean Noble Anderson, Roberto Blanco, Leonidas Lampropoulos, Benjamin C. Pierce, Andrew Tolmach                
  ([doi](https://doi.org/10.48550/arXiv.2105.00417))

* **Speculation at Fault: Modeling and Testing Microarchitectural Leakage of CPU Exceptions** (USENIX Security 2023)         
  Jana Hofmann, Emanuele Vannacci, Cédric Fournet, Boris Köpf, Oleksii Oleksenko          
  ([pdf](https://www.usenix.org/system/files/usenixsecurity23-hofmann.pdf))

* **Hide and Seek with Spectres: Efficient discovery of speculative information leaks with random testing** (IEEE S&P 2023)               
  Oleksii Oleksenko, Marco Guarnieri, Boris Köpf, Mark Silberstein              
  ([doi](https://doi.ieeecomputersociety.org/10.1109/SP46215.2023.10179391)) 
 
* **QuickerCheck: Implementing and Evaluating a Parallel Run-Time for QuickCheck** (IFL 2023)     
  Robert Krook, Nicholas Smallbone, Bo Joel Svensson, Koen Claessen    
  ([doi](https://dl.acm.org/doi/10.1145/3652561.3652570))      

* **Don’t Go Down the Rabbit Hole: Reprioritizing Enumeration for Property-Based Testing** (Haskell 2023)     
  Segev Elazar Mittelman, Alvin Resnick, Ivan Perez, Alwyn Goodloe, Leonidas Lampropoulos        
  ([doi](https://doi.org/10.1145/3609026.3609730))      

* **falsify: Internal Shrinking Reimagined for Haskell** (Haskell 2023)     
  Edsko de Vries        
  ([doi](https://doi.org/10.1145/3609026.3609733))         

* **PropProof: Free Model-Checking Harnesses from PBT** (FSE 2023)             
  Yoshiki Takashima        
  ([doi](https://doi.org/10.1145/3611643.3613863))

* **MUTAGEN: Reliable Coverage-Guided, Property-Based Testing using Exhaustive Mutations** (ICSTW 2023)         
  Agustín Mista, Alejandro Russo         
  ([pdf](https://www.mista.me/assets/pdf/icst23-preprint.pdf))

* **SPECTACULAR: Finding Laws from 25 Trillion Terms** (ICST 2023)           
  Matthías Páll Gissurarson, Diego Roque, James Koppel      
  ([pdf](https://mpg.is/papers/gissurarson2023spectacular-extended.pdf))             

* **How Developers Implement Property-Based Tests** (ICSME 2023)      
  Arthur Lisboa Corgozinho,Marco Tulio Valente, Henrique Rocha          
  ([doi](https://ieeexplore.ieee.org/document/10336336)) 

* **Randomized Testing of RISC-V CPUs using Direct Instruction Injection** (IEEE Design & Test 2023)         
  Alexandre Joannou, Peter Rugg, Jonathan Woodruff, Franz A. Fuchs, Marno van der Maas, Matthew Naylor, Michael Roe, Robert N. M. Watson, Peter G. Neumann, Simon W. Moore         
  ([doi](https://ieeexplore.ieee.org/document/10083100))            

* **Evaluating Soundness of a Gradual Verifier with Property Based Testing** (POPL 2023 SRC)        
  Jan-Paul Ramos-Dávila          
  ([pdf](https://janpaul.pl/assets/pdfs/popl_src23.pdf))        

* **Deriving Test Input Generators Through Program Inversion** (womENcourage 2023)              
  Sophie Bosio             
  ([pdf](https://womencourage.acm.org/2023/wp-content/uploads/2023/06/womencourage2023-posters-paper93.pdf))             

* **A Formal Model of Checked C** (JCS 2023, initially appeared at CSF 2022)             
  Liyi Li, Yiyun Liu, Deena Postol, Leonidas Lampropoulos, David Van Horn, Michael Hicks             
  ([doi](https://doi.org/10.3233/JCS-230040))             

* **Generating Conforming Programs with Xsmith** (GPCE 2023)             
  William Gallard Hatch, Pierce Darragh, Sorawee Porncharoenwase, Guy Watson, Eric Eide             
  ([doi](https://doi.org/10.1145/3624007.3624056))             

### 2022
* **Logarithm and Program Testing** (POPL 2022)    
  Kuen-Bang Hou (Favonia), Zhuyang Wang       
  ([doi](https://dl.acm.org/doi/10.1145/3498726))

* **Quickstrom: property-based acceptance testing with LTL specifications** (PLDI 2022)        
  Liam O'Connor, Oskar Wickström      
  ([doi](https://doi.org/10.1145/3519939.3523728))

* **Computing correctly with inductive relations** (PLDI 2022)              
  Zoe Paraskevopoulou, Aaron Eline, Leonidas Lampropoulos             
  ([doi](https://doi.org/10.1145/3519939.3523707))                     

* **A Completely Unique Account of Enumeration** (ICFP 2022)   
  Cas van der Rest, Wouter Swierstra    
  ([doi](https://dl.acm.org/doi/pdf/10.1145/3547636))    

* **Random Testing of a Higher-Order Blockchain Language** (ICFP 2022)     
  Tram Hoang, Anton Trunov, Leonidas Lampropoulos, Ilya Sergey        
  ([doi](https://dl.acm.org/doi/10.1145/3547653))       

* **Testing Dafny (Experience Paper)** (ISSTA 2022)              
  Ahmed Irfan, Sorawee Porncharoenwase, Zvonimir Rakamarić, Neha Rungta, Emina Torlak             
  ([doi](https://doi.org/10.1145/3533767.3534382))             

* **Parsing Randomness** (OOPSLA 2022)      
  Harrison Goldstein, Benjamin C. Pierce       
  ([doi](https://dl.acm.org/doi/abs/10.1145/3563291))

* **Revizor: Testing Black-Box CPUs against Speculation Contracts** (ASPLOS 2022)                 
  Oleksii Oleksenko, Christof Fetzer, Boris Köpf, Mark Silberstein              
  ([doi](https://doi.org/10.1145/3503222.3507729)) 

* **Some Problems with Properties: A Study on Property-Based Testing in Industry** (HATRA 2022)    
  Harrison Goldstein, Joseph W. Cutler, Adam Stein, Andrew Head, Benjamin C. Pierce      
  ([pdf](https://harrisongoldste.in/papers/hatra2022.pdf))          

* **Automated, Targeted Testing of Property-Based Testing Predicates** (Programming 2022)           
  Tim Nelson, Elijah Rivera, Sam Soucie, Megan Del Vecchio, John Wrenn, Shriram Krishnamurthi          
  ([pdf](https://arxiv.org/pdf/2111.10414))                    

* **Functional Pearl: Holey Generators!**    
  Joseph W. Cutler, Harrison Goldstein, Koen Claessen, John Hughes, Benjamin C. Pierce    
  ([pdf](https://cutler.pl/assets/holey.pdf))

* **Learning Good Generators for Property-Based Testing** (PLDI 2022 SRC)        
  Joseph W. Cutler         
  ([pdf](https://cutler.pl/assets/bandits.pdf))  

* **Property-Based Testing: Climbing the Stairway to Verification** (SLE 2022)              
  Zilin Chen, Christine Rizkallah, Liam O'Connor, Partha Susarla, Gerwin Klein, Gernot Heiser, Gabriele Keller             
  ([doi](https://doi.org/10.1145/3567512.3567520))             

### 2021
* **Do Judge a Test by its Cover: Combining Combinatorial and Property-Based Testing** (ESOP 2021)      
  Harrison Goldstein, John Hughes, Leonidas Lampropoulos, Benjamin C. Pierce      
  ([doi](https://dl.acm.org/doi/10.1007/978-3-030-72019-3_10))

* **SyRust: Automatic Testing of Rust Libraries with Semantic-Aware Program Synthesis** (PLDI 2021)          
  Yoshiki Takashima, Ruben Martins, Limin Jia, Corina S. Păsăreanu          
  ([doi](https://doi.org/10.1145/3453483.3454084))    

* **Data-Driven Abductive Inference of Library Specifications** (OOPSLA 2021)      
  Zhe Zhou, Robert Dickerson, Benjamin Delaware, Suresh Jagannathan      
  ([doi](https://dl.acm.org/doi/10.1145/3485493))      

* **Using Lightweight Formal Methods to Validate a Key-Value Storage Node in Amazon S3** (SOSP 2021)     
  James Bornholt, Rajeev Joshi, Vytautas Astrauskas, Brendan Cully, Bernhard Kragl, Seth Markle, Kyle Sauri, Drew Schleit, Grant Slatton, Serdar Tasiran, Jacob Van Geffen, Andrew Warfield         
  ([doi](https://dl.acm.org/doi/10.1145/3477132.3483540))

* **Resolvable Ambiguity: Principled Resolution of Syntactically Ambiguous Programs** (CC 2021)               
  Viktor Palmkvist, Elias Castegren, Philipp Haller, David Broman           
  ([doi](https://doi.org/10.1145/3446804.3446846))

* **Strong automated testing of OCaml libraries** (JFLA 2021)    
  François Pottier         
  ([pdf](https://inria.hal.science/hal-03049511v1/file/pottier-monolith-2021.pdf))          

* **Parafuzz: Coverage-guided Property Fuzzing for Multicore OCaml programs** (OCaml 2021)      
  Sumit Padhiyar, Adharsh Kamath, KC Sivaramakrishnan         
  ([url](https://icfp21.sigplan.org/details/ocaml-2021-papers/9/Parafuzz-Coverage-guided-Property-Fuzzing-for-Multicore-OCaml-programs))

* **Property-Based Testing for OCaml through Coq** (OCaml 2021)              
  Paaras Bhandari, Leonidas Lampropoulos          
  ([pdf](https://lemonidas.github.io/pdf/TestingOcamlThroughCoq.pdf))        

* **Using Relational Problems to Teach Property-Based Testing** (Programming 2021)          
  John Wrenn, Tim Nelson, Shriram Krishnamurthi         
  ([doi](https://programming-journal.org/2021/5/9/))

* **PyH2: Using PyMTL3 to Create Productive and Open-Source Hardware Testing Methodologies** (IEEE Design & Test 2021)            
  Shunning Jiang, Yanghui Ou, Peitian Pan, Kaishuo Cheng, Yixiao Zhang, Christopher Batten              
  [pdf](https://www.csl.cornell.edu/~cbatten/pdfs/jiang-pyh2-dt2021.pdf)     

* **Finding Bugs with Specification-Based Testing is Easy!** (Programming 2021)               
  Janice Chin, David Pearce             
  ([doi](https://doi.org/10.22152/programming-journal.org/2021/5/13))             

* **Automated Random Testing of Numerical Constrained Types** (CP 2021)              
  Ghiles Ziat, Matthieu Dien, Vincent Botbol             
  ([doi](https://doi.org/10.4230/LIPIcs.CP.2021.59))             

* **Towards Substructural Property-Based Testing** (LOPSTR 2021)             
  Marco Mantovani, Alberto Momigliano             
  ([doi](https://doi.org/10.1007/978-3-030-98869-2_6))             
  
### 2020 
- **Test-Case Reduction via Test-Case Generation: Insights from the Hypothesis Reducer** (ECOOP 2020)          
  David R. MacIver, Alastair F. Donaldson               
  ([doi](https://doi.org/10.4230/LIPIcs.ECOOP.2020.13))

* **Testing Differential Privacy with Dual Interpreters** (OOPSLA 2020)             
  Hengchu Zhang, Edo Roth, Benjamin Pierce, Aaron Roth, Andreas Haeberlen          
  ([doi](https://doi.org/10.1145/3428233))

* **Validation of Abstract Side-Channel Models for Computer Architectures** (CAV 2020)
  Hamed Nemati, Pablo Buiras, Andreas Lindner, Roberto Guanciale, Swen Jacobs
  ([doi](https://doi.org/10.1007/978-3-030-53288-8_12))            

* **Quickly Generating Diverse Valid Test Inputs with Reinforcement Learning** (ICSE 2020)      
  Sameer Reddy, Caroline Lemieux, Rohan Padhye, Koushik Sen         
  ([doi](https://doi.org/10.1145/3377811.3380399))         

* **A Simple State-Machine Framework for Property-Based Testing in OCaml** (OCaml 2020)     
  Jan Midtgaard    
  ([pdf](https://janmidtgaard.dk/papers/Midtgaard%3aOCaml20.pdf))

* **Finding and understanding bugs in FPGA synthesis tools** (FPGA 2020)         
  Yann Herklotz, John Wickerson          
  ([doi](https://dl.acm.org/doi/10.1145/3373087.3375310))

* **QuickREST: Property-based Test Generation of OpenAPI-Described RESTful APIs** (ICST 2020)              
  Stefan Karlsson, Adnan Čaušević, Daniel Sundmark             
  ([doi](https://doi.org/10.1109/ICST46399.2020.00023))             

* **Shrinking Counterexamples in Property-Based Testing with Genetic Algorithms** (CEC 2020)             
  Fang-Yi Lo, Chao-Hong Chen, Ying-ping Chen             
  ([doi](https://doi.org/10.1109/CEC48606.2020.9185807))            

* **Hyperfuzzing for SoC security validation** (ICCAD 2020)              
  Sujit Kumar Muduli, Gourav Takhar, Pramod Subramanyan              
  ([doi](https://doi.org/10.1145/3400302.3415709))

* **Luck: A Probabilistic Language for Testing**             
  (*Foundations of Probabilistic Programming*, Cambridge University Press 2020)             
  Leonidas Lampropoulos, Benjamin C. Pierce, Li-yao Xia, Diane Gallois-Wong, Cătălin Hriţcu, John Hughes             
  ([doi](https://doi.org/10.1017/9781108770750.014))             

* **Clotho: A Racket Library for Parametric Randomness** (Scheme 2020)             
  Pierce Darragh, William Gallard Hatch, Eric Eide             
  ([pdf](https://arxiv.org/pdf/2101.06759))             

### 2019       
* **Type-Guided Worst-Case Input Generation** (POPL 2019)           
  Di Wang, Jan Hoffmann          
  ([doi](https://doi.org/10.1145/3290326))                

* **Coverage guided, property based testing** (OOPSLA 2019)       
  Leonidas Lampropoulos, Michael Hicks, Benjamin C. Pierce       
  ([doi](https://dl.acm.org/doi/10.1145/3360607))           

* **Verifying software network functions with no verification expertise** (SOSP 2019)              
  Arseniy Zaostrovnykh, Solal Pirelli, Rishabh Iyer, Matteo Rizzo, Luis Pedrosa, Katerina Argyraki, George Candea         
  ([doi](https://doi.org/10.1145/3341301.3359647))

* **From C to interaction trees: specifying, verifying, and testing a networked server** (CPP 2019)             
  Nicolas Koh, Yao Li, Yishuai Li, Li-yao Xia, Lennart Beringer, Wolf Honoré, William Mansky, Benjamin C. Pierce, Steve Zdancewic           
  ([doi](https://doi.org/10.1145/3293880.3294106))

* **Model-based testing of networked applications** (ISSTA 2019)                
  Yishuai Li, Benjamin C. Pierce, Steve Zdancewic        
  ([doi](https://doi.org/10.1145/3460319.3464798))    

* **Deriving compositional random generators** (IFL 2019)            
  Agustín Mista, Alejandro Russo        
  ([doi](https://doi.org/10.1145/3412932.3412943))

* **Generating Random Structurally Rich Algebraic Data Type Values** (AST 2019)              
  Agustín Mista, Alejandro Russo          
  ([pdf](https://www.mista.me/assets/pdf/ast19.pdf))         

* **Semantic Fuzzing with Zest** (ISSTA 2019)               
  Rohan Padhye, Caroline Lemieux, Koushik Sen, Mike Papadakis, Yves Le Traon               
  ([doi](https://doi.org/10.1145/3339069))               

* **JQF: Coverage-Guided Property-Based Testing in Java** (ISSTA 2019)              
  Rohan Padhye, Caroline Lemieux, Koushik Sen             
  ([doi](https://doi.org/10.1145/3293882.3339002))             

* **Validity Fuzzing and Parametric Generators for Effective Random Testing** (ICSE 2019, Poster Track)              
  Rohan Padhye, Caroline Lemieux, Koushik Sen, Mike Papadakis, Yves Le Traon             
  ([doi](https://doi.org/10.1109/ICSE-Companion.2019.00107))             

* **Property-Based Test Case Generators for Free** (TAP 2019)              
  Emanuele De Angelis, Fabio Fioravanti, Adrián Palacios, Alberto Pettorossi, Maurizio Proietti             
  ([doi](https://doi.org/10.1007/978-3-030-31157-5_12))             

* **How to Specify It!** (TFP 2019)              
  John Hughes             
  ([doi](https://doi.org/10.1007/978-3-030-47147-7_4))             

* **Hypothesis: A new approach to property-based testing** (JOSS 2019)               
  David R. MacIver, Zac Hatfield-Dodds, and many other contributors             
  ([doi](https://doi.org/10.21105/joss.01891))             

* **Automatic and scalable detection of logical errors in functional programming assignments** (OOPSLA 2019)              
  Dowon Song, Myungho Lee, Hakjoo Oh             
  ([doi](https://doi.org/10.1145/3360614))             

### 2018 
* **Generating Good Generators for Inductive Relations** (POPL 2018)     
  Leonidas Lampropoulos, Zoe Paraskevopoulou, Benjamin C. Pierce        
  ([doi](https://dl.acm.org/doi/10.1145/3158133))      
    
* **Keep your laziness in check** (ICFP 2018)     
  Kenny Foner, Hengchu Zhang, Leonidas Lampropulos      
  ([doi](https://dl.acm.org/doi/10.1145/3236797))

* **Engineering with Logic: Rigorous Test-Oracle Specification and Validation for TCP/IP and the Sockets API** (JACM 2018)                 
  Steve Bishop, Matthew Fairbairn, Hannes Mehnert, Michael Norrish, Tom Ridge, Peter Sewell, Michael Smith, Keith Wansbrough           
  ([doi](https://doi.org/10.1145/3243650))    

* **Branching processes for QuickCheck generators** (Haskell 2018)              
  Agustín Mista, Alejandro Russo, John Hughes             
  ([doi](https://doi.org/10.1145/3242744.3242747))           

* **AutoBench: Comparing the Time Performance of Haskell Programs** (Haskell 2018)         
  Martin A. T. Handley, Graham Hutton          
  ([doi](https://doi.org/10.1145/3299711.3242749))

* **Understanding Formal Specifications through Good Examples** (Erlang 2018)               
  Alex Gerdes, John Hughes, Nicholas Smallbone, Stefan Hanenberg, Sebastian Ivarsson, Meng Wang              
  ([doi](https://doi.org/10.1145/3239332.3242763))             

* **Cheap Remarks about Concurrent Programs** (FLOPS 2018)          
  Michael Walker, Colin Runciman              
  ([doi](https://doi.org/10.1007/978-3-319-90686-7_17))            

* **Developments in Property-Based Testing (Invited Talk)** (PEPM 2018)              
  Jan Midtgaard             
  ([doi](https://doi.org/10.1145/3168896))             

* **Regenerate: A Language Generator for Extended Regular Expressions with an application to test case generation** (GPCE 2018)             
  Gabriel Radanne, Peter Thiemann             
  ([doi](https://doi.org/10.1145/3278122.3278133))             

* **Test generation for higher-order functions in dynamic languages** (OOPSLA 2018)             
  Marija Selakovic, Michael Pradel, Rezwana Karim, Frank Tip             
  ([doi](https://doi.org/10.1145/3276531))                

* **Property Based Testing of C Code from Haskell** (Bachelor's Thesis, University of New South Wales)            
  Alexander Hodges                
  ([pdf](https://people.eng.unimelb.edu.au/rizkallahc/theses/alex-hodges-honours-thesis.pdf))           

### 2017
* **Beginner's luck: a language for property-based generators** (POPL 2017)    
  Leonidas Lampropoulos, Diane Gallois-Wong, Cătălin Hriţcu, John Hughes, Benjamin C. Pierce, Li-yao Xia     
  ([pdf](https://lemonidas.github.io/pdf/Luck.pdf))                       

* **Effect-driven QuickChecking of compilers** (ICFP 2017)       
  Jan Midtgaard, Mathias Nygaard Justesen, Patrick Kasting, Flemming Nielson, Hanne Riis Nielson       
  ([doi](https://doi.org/10.1145/3110259))

* **Ode on a Random Urn (Functional Pearl)** (Haskell 2017)       
  Leonidas Lampropoulos, Antal Spector-Zabusky, Kenny Foner    
  ([doi](https://doi.org/10.1145/3122955.3122959))      

* **Speculate: discovering conditional equations and inequalities about black-box functions by reasoning from test results** (Haskell 2017)          
  Rudy Braquehais, Colin Runciman          
  ([doi](https://doi.org/10.1145/3122955.3122961))        

* **Extrapolate: generalizing counterexamples of functional test properties** (IFL 2017)            
  Rudy Braquehais, Colin Runciman                  
  ([doi](https://doi.org/10.1145/3205368.3205371))             

* **QuickChecking Patricia Trees** (TFP 2017)    
  Jan Midtgaard    
  ([pdf](https://janmidtgaard.dk/papers/Midtgaard%3aTFP17.pdf))            

* **Quick Specifications for the Busy Programmer** (JFP 2017)      
  Nicholas Smallbone, Moa Johansson, Koen Claessen, Maximilian Algehed         
  ([doi](https://www.cambridge.org/core/journals/journal-of-functional-programming/article/quick-specifications-for-the-busy-programmer/1E1E8A11F91A927DD56AF08280A9F58D))

* **Fair Enumeration Combinators** (JFP 2017)                
  Max S. New, Burke Fetscher, Robert Bruce Findler, Jay McCarthy                
  ([doi](https://doi.org/10.1017/S0956796817000107)) 

* **Failing faster: overlapping patterns for property-based testing** (PADL 2017)      
  Jonathan Fowler, Graham Hutton             
  ([doi](https://doi.org/10.1007/978-3-319-51676-9_7))

* **ChimpCheck: Property-Based Randomized Test Generation for Interactive Apps** (Onward! 2017)
  Edmund S. L. Lam, Peilun Zhang, Bor-Yuh Evan Chang       
  ([doi](https://doi.org/10.1145/3133850.3133853))           

* **Testing with Crowbar** (OCaml 2017)     
  Stephen Dolan, Mindy Preston      
  ([url](https://icfp17.sigplan.org/details/ocaml-2017-talks/12/Testing-with-Crowbar))     

* **Targeted property-based testing** (ISSTA 2017)              
  Andreas Löscher, Konstantinos Sagonas             
  ([doi](https://doi.org/10.1145/3092703.3092711))             

* **The Cogent Case for Property-Based Testing** (PLOS 2017)              
  Zilin Chen, Liam O'Connor, Gabriele Keller, Gerwin Klein, Gernot Heiser             
  ([doi](https://doi.org/10.1145/3144555.3144556))             

* **QuickFuzz testing for fun and profit** (JSS 2017)              
  Gustavo Grieco, Martín Ceresa, Agustín Mista, Pablo Buiras             
  ([doi](https://doi.org/10.1016/j.jss.2017.09.018))             

* **A simple incremental development of a property-based testing tool (Functional Pearl)**      
  Rudy Braquehais, Michael Walker, José Manuel Calderón Trilla, Colin Runciman    
  ([pdf](http://jmct.cc/pearlcheck.pdf))            

* **Statistical Model Checking Meets Property-Based Testing** (ICST 2017)             
  Bernhard K. Aichernig, Richard Schumi             
  ([doi](https://doi.org/10.1109/ICST.2017.42))             

### 2016 
* **Experience report: growing and shrinking polygons for random testing of computational geometry algorithms** (ICFP 2016)              
  Ilya Sergey              
  ([doi](https://doi.org/10.1145/2951913.2951927))              

* **FitSpec: refining property sets for functional testing** (Haskell 2016)     
  Rudy Braquehais, Colin Runciman      
  ([doi](https://doi.org/10.1145/2976002.2976003))

* **QuickFuzz: an automatic random fuzzer for common file formats** (Haskell 2016)           
  Gustavo Grieco, Martín Ceresa, Pablo Buiras           
  ([doi](https://doi.org/10.1145/2976002.2976017))             

* **Mysteries of DropBox: Property-Based Testing of a Distributed Synchronization Service** (ICST 2016)    
  John Hughes, Benjamin C. Pierce, Thomas Arts, Ulf Norell       
  ([doi](https://ieeexplore.ieee.org/document/7515466))

* **Testing Noninterference, Quickly** (JFP 2016, appeared initially at ICFP 2013)           
  Cătălin Hriţcu, Leonidas Lampropoulos, Antal Spector-Zabusky, Arthur Azevedo Amorim, Maxime Denes, John Hughes, Benjamin C. Pierce, Dimitrios Vytiniotis     
  ([doi](https://doi.org/10.1017/S0956796816000058))

* **Find more bugs with QuickCheck!** (AST 2016)              
  John Hughes, Ulf Norell, Nicholas Smallbone, Thomas Arts             
  ([doi](https://doi.org/10.1145/2896921.2896928))             

* **How well are your requirements tested?** (ICST 2016)              
  Thomas Arts, John Hughes         
  ([pdf](https://publications.lib.chalmers.se/records/fulltext/232552/local_232552.pdf))             

* **Experiences with QuickCheck: Testing the Hard Stuff and Staying Sane**                  
  (*A List of Successes That Can Change the World*, Essays Dedicated to Philip Wadler on the Occasion of His 60th Birthday)      
  John Hughes       
  ([doi](https://link.springer.com/chapter/10.1007/978-3-319-30936-1_9))        

* **CurryCheck: Checking Properties of Curry Programs** (LOPSTR 2016)             
  Michael Hanus         
  ([doi](https://doi.org/10.1007/978-3-319-63139-4_13))             

* **Formalising Luck: Improved Probabilistic Semantics for Property-Based Generators** (INRIA Internship Report)          
  Diane Gallois-Wong, Cătălin Hriţcu           
  ([pdf](https://catalin-hritcu.github.io/students/diane/report.pdf))                 

* **Advances in Property-Based Testing for αProlog** (TAP 2016)             
  James Cheney, Alberto Momigliano, Matteo Pessina             
  ([doi](https://doi.org/10.1007/978-3-319-41135-4_3))             

* **Making our Own Luck: A Language for Random Generators** (PPS 2016, extended abstract)             
  Leonidas Lampropoulos, Benjamin C. Pierce, Cătălin Hriţcu, John Hughes, Zoe Paraskevopoulou, Li-yao Xia             
  ([pdf](https://lemonidas.github.io/pdf/Luck.PPS.pdf))             

### 2015 
* **Making Random Judgments: Automatically Generating Well-Typed Terms from the Definition of a Type-System** (ESOP 2015)      
  Burke Fetscher, Koen Claessen, Michał Pałka, John Hughes, Robert Bruce Findler        
  ([doi](https://doi.org/10.1007/978-3-662-46669-8_16))

* **Type Targeted Testing** (ESOP 2015)             
  Eric L. Seidel, Niki Vazou, Ranjit Jhala                
  ([doi](https://doi.org/10.1007/978-3-662-46669-8_33))          

* **Generating constrained random data with uniform distribution** (JFP 2015)        
  Koen Claessen, Jonas Duregård, Michał Pałka                   
  ([doi](https://doi.org/10.1017/S0956796815000143)

* **SibylFS: formal specification and oracle-based testing for POSIX and real-world file systems** (SOSP 2015)           
  Tom Ridge, David Sheets, Thomas Tuerk, Andrea Giugliano, Anil Madhavapeddy, Peter Sewell            
  ([doi](https://doi.org/10.1145/2815400.2815411))           

* **Foundational Property-Based Testing** (ITP 2015)      
  Zoe Paraskevopoulou, Cătălin Hriţcu, Maxime Dénès, Leonidas Lampropoulos, Benjamin C. Pierce     
  ([doi](https://link.springer.com/chapter/10.1007/978-3-319-22102-1_22))

* **Déjà Fu: a concurrency testing library for Haskell** (Haskell 2015)            
  Michael Walker, Colin Runciman           
  ([doi](https://doi.org/10.1145/2887747.2804306))

* **Linking Unit Tests and Properties** (Erlang 2015)         
  Alex Gerdes, John Hughes, Nick Smallbone, Meng Wang        
  ([pdf](https://smallbone.se/))       

* **Quickchecking Static Analysis Properties** (ICST 2015)        
  Jan Midtgaard, Anders Møller     
  ([pdf](https://janmidtgaard.dk/papers/Midtgaard-Moeller%3aSTVR17.pdf))             

* **Towards a Theory of Reach** (TFP 2015)      
  Jonathan Fowler, Graham Hutton      
  ([doi](https://doi.org/10.1007/978-3-319-39110-6_2))     

* **Testing AUTOSAR software with QuickCheck** (ICSTW 2015)            
  Thomas Arts, John Hughes, Ulf Norell, Hans Svensson              
  ([doi](https://ieeexplore.ieee.org/document/7107466))

* **Graphical editing support for QuickCheck models** (ICSTW 2015)            
  Thomas Arts, Kirill Bogdanov, Alex Gerdes, John Hughes      
  ([pdf](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7107473))

* **Hypertesting: The Case for Automated Testing of Hyperproperties** (HotSpot 2015)           
  Johannes Kinder            
  ([pdf](https://athene-forschung.unibw.de/doc/127189/127189.pdf))               

* **A Generic Synthesisable Test Bench** (MEMOCODE 2015)         
  Matthew Naylor, Simon Moore         
  ([pdf](https://www.cl.cam.ac.uk/~swm11/research/papers/memocode2015.pdf)) 

* **Relatively complete counterexamples for higher-order programs** (PLDI 2015)             
  Phúc C. Nguyễn, David Van Horn             
  ([doi](https://doi.org/10.1145/2813885.2737971))             

* **Integrating Functional Logic Programming with Constraint Solving for Random Generation of Structured Data** (INRIA Internship Report)     
  Li-yao Xia, Cătălin Hriţcu              

### 2014 
- **SmartCheck: automatic and efficient counterexample reduction and generalization** (Haskell 2014)           
  Lee Pike        
  ([doi](https://doi.org/10.1145/2775050.2633365))

- **An expressive semantics of mocking** (FASE 2014)                  
  Josef Svenningsson, Hans Svensson, Nicholas Smallbone, Thomas Arts, Ulf Norell, John Hughes               
  ([pdf](https://smallbone.se/papers/mocking-tr.pdf))    

- **A Coq Framework For Verified Property-Based Testing** (INRIA Internship Report 2014)          
  Zoe Paraskevopoulou, Cătălin Hriţcu       
  ([pdf](https://catalin-hritcu.github.io/publications/verified-testing-report.pdf))   

- **QuickChick: Property-Based Testing for Coq** (Coq Workshop 2014)             
  Maxime Dénès, Cătălin Hriţcu, Leonidas Lampropoulos, Zoe Paraskevopoulou, Benjamin C. Pierce             
  ([pdf](https://lemonidas.github.io/pdf/QuickChickCoq.pdf))             

- **Automatic Testing of Operation Invariance** (WFLP 2014)             
  Tobias Gödderz, Janis Voigtländer             
  ([pdf](https://ceur-ws.org/Vol-1335/wflp2014_paper9.pdf))             

- **On Shrinking Randomly Generated Load Tests** (Erlang 2014)             
  Thomas Arts             
  ([doi](https://doi.org/10.1145/2633448.2633452))             

- **Jsongen: a QuickCheck Based Library for Testing JSON Web Services** (Erlang 2014)             
  Clara Benac Earle, Lars-Åke Fredlund, Ángel Herranz, Julio Mariño             
  ([doi](https://doi.org/10.1145/2633448.2633454))             

### 2013    
* **Automating inductive proofs using theory exploration** (CADE 2013)       
  Koen Claessen, Moa Johansson, Dan Rosén, Nicholas Smallbone        
  ([doi](https://link.springer.com/chapter/10.1007/978-3-642-38574-2_27))      

* **Splittable Pseudorandom Number Generators using Cryptographic Hashing** (Haskell 2013)      
  Koen Claessen, Michał H. Pałka       
  ([doi](https://doi.org/10.1145/2503778.2503784))       

* **Applying random testing to a base type environment (Experience Report)** (ICFP 2013)            
  Vincent St-Amour, Neil Toronto          
  ([doi](https://doi.org/10.1145/2544174.2500616))

* **Testing Blocking Operations with QuickCheck’s Component Library** (Erlang 2013)       
  Ulf Norell, Hans Svensson, Thomas Arts         
  ([doi](https://doi.org/10.1145/2505305.2505310))       

* **Random Testing of Purely Functional Abstract Datatypes: Guidelines for Dealing with Operation Invariance** (PPDP 2013)       
  Stefan Holdermans       
  ([doi](https://doi.org/10.1145/2505879.2505880))       

### 2012 
* **Run your research: on the effectiveness of lightweight mechanization** (POPL 2012)              
  Casey Klein, John Clements, Christos Dimoulas, Carl Eastlund, Matthias Felleisen, Matthew Flatt, Jay A. McCarthy, Jon Rafkind, Sam Tobin-Hochstadt, Robert Bruce Findler              
  ([doi](https://doi.org/10.1145/2103621.2103691))              

* **Shrinking and showing functions (Functional Pearl)** (Haskell 2012)       
  Koen Claessen           
  ([doi](https://doi.org/10.1145/2430532.2364516))       

* **Feat: functional enumeration of algebraic types** (Haskell 2012)           
  Jonas Duregård, Patrik Jansson, Meng Wang      
  ([doi](https://doi.org/10.1145/2364506.2364515))            
  
* **Testing type class laws** (Haskell 2012)        
  Johan Jeuring, Patrik Jansson, Cláudio Amaral        
  ([doi](https://doi.org/10.1145/2364506.2364514))

* **Advances in Lazy SmallCheck** (IFL 2012)         
  Jason S. Reich, Matthew Naylor, Colin Runciman         
  ([doi](https://doi.org/10.1007/978-3-642-41582-1_4))

* **Boosting the Permissiveness of Dynamic Information-Flow Tracking by Testing** (ESORICS 2012)        
  Arnar Birgisson, Daniel Hedin, Andrei Sabelfeld              
  ([doi](https://doi.org/10.1007/978-3-642-33167-1_4))

* **The Racket virtual machine and randomized testing** (Higher-Order and Symbolic Computation 2012)               
  Casey Klein, Matthew Flatt, Robert Bruce Findler                
  ([doi](https://doi.org/10.1007/s10990-013-9091-1))               

* **Smart Testing of Functional Programs in Isabelle** (LPAR 2012)              
  Lukas Bulwahn             
  ([doi](https://doi.org/10.1007/978-3-642-28717-6_14))             

* **A First Step in the Design of a Formally Verified Constraint-Based Testing Tool: FocalTest** (TAP 2012)             
  Matthieu Carlier, Catherine Dubois, Arnaud Gotlieb             
  ([doi](https://doi.org/10.1007/978-3-642-30473-6_5))             

### 2011  
* **Testing an Optimising Compiler by Generating Random Lambda Terms** (AST 2011)         
  Michał H. Pałka, Koen Claessen, Alejandro Russo, John Hughes         
  ([doi](https://dl.acm.org/doi/10.1145/1982595.1982615))

* **Testing a database for race conditions with QuickCheck** (Erlang 2011)           
  John Hughes, Hans Bolinder       
  ([doi](https://doi.org/10.1145/2034654.2034667))

* **Accelerating Race Condition Detection through Procrastination** (Erlang 2011)                
  Thomas Arts, John Hughes, Ulf Norell, Nicholas Smallbone, Hans Svensson           
  ([pdf](https://smallbone.se/papers/procrastination.pdf))        

* **A PropEr integration of types and function specifications with property-based testing** (Erlang 2011)              
  Manolis Papadakis, Konstantinos Sagonas             
  ([doi](https://doi.org/10.1145/2034654.2034663))             

* **Smart test data generators via logic programming** (ICLP 2011)              
  Lukas Bulwahn             
  ([doi](https://doi.org/10.4230/LIPIcs.ICLP.2011.139))             

* **Lazy Generation of Canonical Test Programs** (IFL 2011)              
  Jason S. Reich, Matthew Naylor, Colin Runciman             
  ([doi](https://doi.org/10.1007/978-3-642-34407-7_5))             

### 2010 
* **Testing Polymorphic Properties** (ESOP 2010)          
  Jean-Philippe Bernardy, Patrik Jansson, Koen Claessen           
  ([doi](https://link.springer.com/chapter/10.1007/978-3-642-11957-6_8))        

* **QuickSpec: Guessing Formal Specifications Using Testing** (TAP 2010)      
  Koen Claessen, Nicholas Smallbone, John Hughes          
  ([doi](https://doi.org/10.1007/978-3-642-13977-2_3))

* **Using Temporal Relations to Specify and Test an Instant Messaging Server** (AST 2010)           
  John Hughes, Ulf Norrell, Jérôme Sautret       
  ([doi](https://doi.org/10.1145/1808266.1808281))

* **FocalTest: A Constraint Programming Approach for Property-Based Testing** (ICSOFT 2010, extended version in Springer CCIS 2013)             
  Matthieu Carlier, Catherine Dubois, Arnaud Gotlieb             
  ([doi](https://doi.org/10.1007/978-3-642-29578-2_9))             

* **Random testing for higher-order, stateful programs** (OOPSLA 2010)             
  Casey Klein, Matthew Flatt, Robert Bruce Findler             
  ([doi](https://doi.org/10.1145/1869459.1869505))             

### 2009
* **Finding Race Conditions in Erlang with QuickCheck and Pulse** (ICFP 2009)         
  Koen Claessen, Michal Palka, Nicholas Smallbone, John Hughes, Hans Svensson, Thomas Arts, Ulf Wiger         
  ([doi](https://doi.org/10.1145/1596550.1596574))

* **Automatic testing of TCP/IP implementations using QuickCheck** (Erlang 2009)             
  Javier Paris, Thomas Arts        
  ([doi](https://doi.org/10.1145/1596600.1596612))       

### 2008 
* **SmallCheck and Lazy SmallCheck: automatic exhaustive testing for small values** (Haskell 2008)    
  Colin Runciman, Matthew Naylor, Fredrik Lindblad   
  ([doi](https://doi.org/10.1145/1411286.1411292))       

* **EasyCheck: test data for free** (FLOPS 2008)           
  Jan Christiansen, Sebastian Fischer         
  ([doi](https://doi.org/10.1007/978-3-540-78969-7_23))            

* **Functional Testing in the Focal Environment** (TAP 2008)             
  Matthieu Carlier, Catherine Dubois             
  ([doi](https://doi.org/10.1007/978-3-540-79124-9_7))             

### 2007
* **Systematic generation of glass-box test cases for functional logic programs** (PPDP 2007)       
  Sebastian Fischer, Herbert Kuchen     
  ([doi](https://doi.org/10.1145/1273920.1273930))      

* **QuickCheck Testing for Fun and Profit** (PADL 2007)              
  John Hughes             
  ([doi](https://doi.org/10.1007/978-3-540-69611-7_1))             

### 2006     
* **Testing Telecoms Software with Quviq QuickCheck** (Erlang 2006)              
  Thomas Arts, John Hughes, Joakim Johansson, Ulf Wiger             
  ([doi](https://doi.org/10.1145/1159789.1159792))             

* **Testing Properties of Generic Functions** (IFL 2006)         
  Patrik Jansson, Johan Jeuring, Laurence Cabenda, Gerbo Engels, Jacob Kleerekoper, Sander Mak, Michiel Overeem, Kees Visser      
  ([doi](https://link.springer.com/chapter/10.1007/978-3-540-74130-5_13))

* **Engineering with Logic: HOL Specification and Symbolic-Evaluation Testing for TCP Implementations** (POPL 2006)              
  Steve Bishop, Matthew Fairbairn, Michael Norrish, Peter Sewell, Michael Smith, Keith Wansbrough        
  ([doi](https://doi.org/10.1145/1111320.1111043))    

### 2005
* **Rigorous Specification and Conformance Testing Techniques for Network Protocols, as applied to TCP, UDP, and Sockets** (SIGCOMM 2005)             
  Steve Bishop, Matthew Fairbairn, Michael Norrish, Peter Sewell, Michael Smith, Keith Wansbrough           
  ([doi](https://doi.org/10.1145/1090191.1080123))         

### 2004
* **Genesys-Pro: Innovations in Test Program Generation for Functional Processor Verification** (IEEE Design & Test 2004)                    
  Allon Adir, Eli Almog, Laurent Fournier, Eitan Marcus, Michal Rimon, Michael Vinov, Avi Ziv                 
  ([doi](https://www.computer.org/csdl/magazine/dt/2004/02/d2084/13rRUNvgyZC))          

* **Random Testing in Isabelle/HOL** (SEFM 2004)              
  Stefan Berghofer, Tobias Nipkow             
  ([doi](https://doi.org/10.1109/SEFM.2004.1347524))             

* **Random Generators for Dependent Types** (ICTAC 2004)             
  Peter Dybjer, Qiao Haiyan, Makoto Takeyama             
  ([doi](https://doi.org/10.1007/978-3-540-31862-0_25))             

* **Verifying Haskell Programs by Combining Testing, Model Checking and Interactive Theorem Proving** (Information and Software Technology 2004)             
  Peter Dybjer, Qiao Haiyan, Makoto Takeyama             
  ([doi](https://doi.org/10.1016/j.infsof.2004.07.002))             

### 2003
* **Combining Testing and Proving in Dependent Type Theory** (TPHOLs 2003)              
  Peter Dybjer, Qiao Haiyan, Makoto Takeyama             
  ([doi](https://doi.org/10.1007/10930755_12))             

### 2002    
* **Testing Monadic Code with QuickCheck** (Haskell 2002)     
  Koen Claessen, John Hughes      
  ([doi](https://doi.org/10.1145/581690.581696))                  

* **Gast: Generic Automated Software Testing** (IFL 2002)              
  Pieter Koopman, Artem Alimarine, Jan Tretmans, Rinus Plasmeijer             
  ([doi](https://doi.org/10.1007/3-540-44854-3_6))             

### 2000 
* **QuickCheck: a lightweight tool for random testing of Haskell programs** (ICFP 2000)        
  Koen Claessen, John Hughes      
  ([doi](https://dl.acm.org/doi/10.1145/351240.351266))

***

## Dissertations          
## 2026
- **Designing Effective Property-Based Testing Frameworks** (PhD Dissertation, University of Maryland)                     
  Alperen Keles           
  ([pdf](https://alperenkeles.com/documents/thesis.pdf))

- **Evaluating a Lua runtime for CN separation-logic testing in Fulminate** (MPhil Dissertation, University of Cambridge)              
  Muhammad Saljuk Gondal             
  ([pdf](https://www.saljuk.com/research/silver-fulminate))                 

## 2025
* **Model-free Stateful Random Testing** (MSc Dissertation, University of Maryland)                     
  Ethan Chou                      
  ([doi](https://drum.lib.umd.edu/items/894f193b-3791-4d0a-900b-86363cbae75f))                     

## 2024 
- **Property-Based Testing for the People** (PhD Dissertation, University of Pennsylvania)        
  Harrison Goldstein          
  ([pdf](https://harrisongoldste.in/papers/dissertation.pdf))

- **Contra: Automatically Finding Algebraic Counterexamples to Property-Based Tests** (MSc Dissertation, University of Oslo)              
  Sophie Adeline Solheim Bosio             
  ([pdf](https://github.com/SophieBosio/contra/blob/main/thesis.pdf))

- **CompFuzzCI: Continuous Integration Fuzz Testing for the Dafny Compiler** (MSc Dissertation, Imperial College London)              
  Karnbongkot Boonriong             
  ([pdf](https://www.doc.ic.ac.uk/~afd/masters_theses/Boonriong.pdf))

## 2023 
- **Language-Based Techniques and Stochastic Models for Automated Testing** (PhD Dissertation, Chalmers University of Technology)         
  Agustín Mista        
  ([pdf](https://www.mista.me/assets/pdf/phd-chalmers.pdf))            

- **fuzz-d: Random Program Generation for Testing Dafny** (MEng Dissertation, Imperial College London)              
  Alex Usher             
  ([pdf](https://www.doc.ic.ac.uk/~afd/masters_theses/Usher.pdf))

- **Random Testing of WebAssembly Implementations Using Semantically Valid Programs** (Masters Thesis, University of Utah)              
  Guy Watson             
  ([pdf](https://www.flux.utah.edu/paper/watson-thesis))

## 2022 
- **Testing by Dualization** (PhD Dissertation, University of Pennsylvania)            
  Yishuai Li       
  ([pdf](https://arxiv.org/pdf/2210.01047))          

## 2020 
- **Efficiency Three Ways: Tested, Verified, and Formalised** (PhD Dissertation, University of Nottingham)      
  Martin Handley       
  ([pdf](https://people.cs.nott.ac.uk/pszgmh/handley-thesis.pdf))

## 2019 
- **Narrowing in on Property-Based Testing** (PhD Dissertation, University of Nottingham)          
  Jonathan Fowler           
  ([pdf](https://people.cs.nott.ac.uk/pszgmh/fowler.pdf))

## 2018 
- **Random Testing for Language Design** (PhD Dissertation, University of Pennsylvania)         
  Leonidas Lampropoulos       
  ([pdf](https://lemonidas.github.io/pdf/Leo-PhD-Thesis.pdf))            

## 2017      
- **Tools for Discovery, Refinement and Generalization of Functional Properties by Enumerative Testing** (PhD Dissertation, University of York)          
  Rudy Braquehais             
  ([pdf](https://matela.com.br/thesis-rudy.pdf))

## 2016
- **Automating Black-Box Property Based Testing** (PhD Dissertation, Chalmers University of Technology)                    
  Jonas Duregård              
  ([pdf](https://publications.lib.chalmers.se/records/fulltext/240807/240807.pdf))             

## 2013     
- **Lightweight Verification of Functional Programs** (PhD Dissertation, Chalmers University of Technology)       
  Nicholas Smallbone       
  ([pdf](https://smallbone.se/papers/thesis.pdf))

## Books
* **QuickChick: Property-Based Testing in Rocq** (Software Foundations, Volume 4)             
  Leonidas Lampropoulos, Benjamin C. Pierce             
  ([url](https://softwarefoundations.cis.upenn.edu/qc-current/index.html))             

* **Property-Based Testing with PropEr, Erlang, and Elixir: Find Bugs Before Your Users Do** (The Pragmatic Bookshelf 2019)             
  Fred Hebert             
  ([url](https://pragprog.com/titles/fhproper/property-based-testing-with-proper-erlang-and-elixir/))             
