# EC602 Final Project Report --- Open-Source Contributions to Rich

**Team Members:** Jason Shao(shao116@bu.edu), Zebang Li(zli8@bu.edu), Zhichen Xu(stevexu@bu.edu)

**Project:** Textualize/Rich

**Project Track:** Track 1 --- Open-Source Contribution

**Repository:** https://github.com/jasonshao116/rich/tree/main

**Demo Video:** [Watch the demo video](https://drive.google.com/file/d/1o2ptJZG-Nx0Ow19teCUpPEr0RrnM7-zb/view?usp=sharing)

## Issue #4247 --- Text Alignment with Wide Padding Characters (Jason Shao)

### Work Completed and Remaining Work

I have fixed Issue #4247 by modifying Text.align() to calculate the display width of the padding character. My solution calculates how many complete padding characters can fit within the available terminal cells and fills any remaining cells with regular spaces. This approach prevents padding from exceeding the requested width while preserving the intended alignment. I also wrote more tests covering left, center, and right alignment; insufficient padding space; regular single-cell padding characters; and style preservation.

The remaining work includes upstream review and addressing any additional feedback from the Rich maintainers before the contribution can be merged into the official repository.

### Design Decisions

**Calculating padding using terminal cell width.** Restricting padding characters to single-cell-width characters limits Rich. Instead, I chose to calculate padding based on the display width of the padding characters by using call_len().

**Handling remaining cells with wide padding characters.** When the available padding space is not evenly divisible by the display width of the padding character, there are three possible approaches: rounding down the number of padding characters, rounding up, or filling the remaining cells with regular spaces. Rounding down would produce text shorter than the requested width, while rounding up would reproduce the original overflow problem. I chose to use as many complete padding characters as possible and fill the remaining cells with regular spaces.

## Issue #4246 -- Text.right_crop(0) clears text without updating its length (Zebang)

### Work Completed and Remaining Work

I reproduced issue#4246, which is Text.right_crop(0) and Text.remove_suffix(""). These two function can clear the text but remain unchanged cached length of text. I added two regression tests in test/test_text.py and updated the right_crop(). The both call clear the text and cache length is zero. Two regression tests are passed after the fix is implemented. All 115 tests in tests/test_text.py were passed in the local machine.

The remaining task is back totests/test_text.py with pytest on the final branch and submit the patch of upstream review.

### Design Decisions

**Update the cached length and style spans directly in right_crop(0).** This way could work, but it will repeat the logic that the Text.plain setter already processes. If the logic changes in future, we need some more time to update some logic twice.

**Reusing the existing Text.plain setter.** I choose this approach, because theText.plain setter can update the text ,cached length and style pans during the text deleting. The remove_suffix('") will apply right_corp(0),so i dont need to change other code.

## Issue #4245 --- Out-of-range negative style start hangs Text slicing (Zhichen Xu)

### Work Completed and Remaining Work

I reproduced issue #4245 and traced the hang to how Text.stylize() and Text.stylize_before() handle out-of-range negative start offsets. I fixed both methods by clamping the calculated start offset to zero and added regression tests. After the fix all the out-of-range test cases passed, confirming the bug fixed.

The remaining work includes providing users an optional parameter to choose how to handle out-of-range cases but considering it may affect other functions I decide not to implement it.

### Design Decisions

**Clip the start offset to zero.** I considered rejecting out-of-range negative starts or clipping them to the beginning of the text. I chose clipping because it preserves the style on the characters that overlap the requested range. Both stylize() and stylize_before() apply this rule before storing the style span.

**Normalize the offset before storing the style span.** I considered handling the invalid offset in Text.divide(), where the hang occurs, or normalizing it in stylize() and stylize_before(), where the span is created. I chose to normalize it when creating the span so that both methods store a valid start offset and Text.divide() can keep its existing search logic.

## AI Usage Log

### Issue #4247

I asked ChatGPT to explain the original issue to me. I used AI to implement the solution based on my design decisions. I also asked AI to write tests to ensure my solution is functional and covers all the edge cases.

**Mistake by AI:** AI initially suggested using integer division to determine the number of padding characters that fit in the available space. The solution becomes problematic when the number of available cells is not evenly divisible by the display width of each padding character. For example, when there are five available cells, and each padding character takes two cells, the integer division would cause the overall display width to be one cell short. I corrected the mistake by filling the remaining cells with regular spaces to ensure the final display width matches the expected width.

### Issue #4246

I used Codex to analyze bugs, draft the patch and design the regression test. Also using CodeX to analyze future risk and make code more easily to read and maintain in future after implementing my approach for bug fixtures.

**Mistake by AI:** In the beginning, CodeX suggested I return immediately when crop to zero. This approach failed my previous regression test. Both tests require the text length update to zero,but the result of this approach remains the original text. THe regression tests are passed after the plain setter is updated.

### Issue #4245

I used ChatGPT to help trace the hang in Text.divide(), draft regression test cases, suggest possible approaches and review the change of code I made to the original code.

**Mistake by AI:** ChatGPT's first draft of the test cases cause the test function to catch timeout failures that are not caused by this bug because it considers a different version of rich. I fixed this by changing the timeout parameter and delete a few test cases that went wrong.
