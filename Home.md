Welcome to the improved-happiness wiki!

Roadmap
=========
- [x] Scrape site to get recipes
    * Scraped close to 36k recipes
    * Data is stored in jsonlines format
    * Have close to 2.6k recipe images; this is not complete
- [ ] Preprocess data
- [ ] Generate tags for recipe -- **Milestone**
    *  Use NB-SVM model
    *  try something else if this is not good enough ? How to decide if it is good enough ??? 
- [ ] try to generate recipes for given tags -- Ambitious
    * obstacles : other than bleu score or others for LM, no easy way to evaluate output 