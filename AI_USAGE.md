# AI usage documentation

## 1. Tools used

Claude, Gemini

## 2. Tasks delegated to AI

* Setting up the project: explaining how to create the shared GitHub repository, the folder structure,
  `.gitignore`, `requirements.txt` and the Python environment in VS Code.
* Reading the assignment and turning it into a work plan.
* writing codes
* fix and explain errors
* creating graphs ant tables
* Explaining the code and the statistical methods to us, step by step



## 3. Examples of important AI-generated code / suggestions

1. **Spike-train generation from ISIs** (`_times_from_isi_sampler`, Q1). Spike times are built as the cumulative sum of strictly positive ISIs. This makes chronological order a property of the construction, so no sorting step is needed.
2. **Gamma ISIs for the regular neuron** instead of Gaussian jitter around 1/rate. A Gamma variable is always positive, and its CV = 1/√k is controlled by a single parameter. This made check C4 (CV vs. 1/√k) possible.
3. **Regex-based `Memory` parser** (Q2). It raises an error on any unexpected format, instead of using `str.replace` chains that could silently produce wrong numbers.
4. **Stratified and adjusted analysis of RAM vs. price** (Q2). Stratifying by laptop type and fitting a multiple regression on log-price shows that about half of the raw RAM effect comes from correlated features.


## 4. How we verified the results

* **Understanding the code.** We went through both notebooks step by step, cell by cell,
  and asked for explanations of every part we did not understand. We made sure we can
  explain each model, method and decision.
* **Running it ourselves.** We ran both notebooks from start to finish on our own
  computers (Restart & Run All) and checked that there are no errors.
* **Checking the text against the output.** We compared the numbers and claims in the
  explanations with the actual tables and figures. This is how mistakes in the text were
  found and corrected (see section 5).
* **Calculations by hand.** We checked some results without the code, for example the
  length of the pause between bursts in the bursting model, and the expected values for
  a few `Memory` values (sizes and storage type).
* **Checking the data in Excel.** We opened the dataset in Excel and confirmed some of the
  numbers from the notebook, such as the number of laptops for each operating system and
  the median price of laptops with 8 GB RAM.
* **Testing the model and the checks.** We changed parameters (firing rates of 5 Hz and
  40 Hz) and deliberately broke one model, to see that the checks behave as expected.
* **Checking outside sources.** We opened the online sources about the prices of the
  outlier laptops and confirmed the price ranges before writing them in the notebook.

## 5. Mistakes and suggestions that we challenged or corrected

1. **Breaking the model on purpose (our own test).** To check that our tests really test
   the model, we replaced the irregular neuron's intervals with a normal distribution
   (mean 50 ms, sd 20 ms). Check C1 failed ("not strictly increasing"), because some
   intervals were negative. After we restored the original code, all checks passed again.
   This also showed us why a Gamma distribution, and not a normal one, was used for the
   regular neuron.

2. **A check that was too strict (Q1, check C2).** When the classifier was tested at
   40 Hz, check C2 failed: it allowed the regular neuron's spike count to differ from
   rate × T by at most 2 spikes. With 200 spikes, small timing errors add up, and the
   count was 197. The simulation was correct, but the threshold was wrong. It now grows
   with the number of spikes. We ran the notebook at 5, 20 and 40 Hz to confirm that all
   checks pass.

3. **Text that did not match the output (Q2).** The first version of the audit summary
   said that "24 rows" are identical except for price, and gave two Dell laptops as an
   example. When we compared the text with the printed table, we saw that there are
   24 pairs (48 rows), and that the two Dell laptops had different processors, so they
   were not a pair. We corrected the text in the notebook and in the README.

4. **A wrong description of a group (Q2, Windows 10 S).** The AI first described the
   8 Windows 10 S laptops as "cheap laptops for students". When we looked at the data,
   6 of them were expensive Microsoft Surface Laptops. We kept the decision to combine
   Windows 10 S with Windows 10, but rewrote the reason based on what is really in the data.

5. **Problems found by the automatic checks while the code was written.** Check C5 showed
   that the first bursting model sometimes split a burst in two, so the intervals inside
   a burst were changed from an exponential to a Gamma distribution. Check C3 first
   failed even though the simulation was correct, because short recordings miss long
   intervals; the test now uses one long recording.