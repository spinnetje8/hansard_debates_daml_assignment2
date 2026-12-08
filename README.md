**Permission**

The robots.txt contains the following:

User-agent: *

Allow: /

This means it is allowed for any User-agent including myself to scrape anything off the web-page. Furthermore, the terms of use and licensing information contains the following: "You are free to copy, publish, distribute and transmit the information."

Sources:
https://api.parliament.uk/robots.txt
https://www.parliament.uk/site-information/copyright-parliament/open-parliament-licence/

**Scraping**

The following two pages from the historic Hansard were scraped:
https://api.parliament.uk/historic-hansard/commons/1896/apr/30/agricultural-land-rating-bill-1#S4V0040P0_18960430_HOC_162
https://api.parliament.uk/historic-hansard/lords/1920/dec/20/agricultube-bill

The html included more than one speech, so the speeches had to be separated first. The further cleaning process included removing excessive line breaks and spaces, as well as column numbers that were scattered throughout the text. The issues that were left in the transcription texts and they were not solved, are expressions between square brackets such as "[..]" and "[Cheers]", and misspellings or errors caused by OCR. 

**Annotations**

The annotation task is about labeling speeches by the members of Parliament in terms of their function in the debate. There are four possible labels: information, argumentation, suggestion, and combination. See the guidelines for detailed instruction on what these labels mean and how to use them. By labeling the speeches we can investigate the distribution of types of speech in the debates and how the members of parliament use their speech. This might be able to tell us about what kind of debate is being held. If the speaker is included, we can see the differences between the members as well, which perhaps could be linked to their status or their function in the debate. These are all interesting questions and topics that can be investigated with the use of the labels and annotion scheme. 


**Pilot**

To test the clarity of the guidelines for the annotation, I piloted 20 texts and compared my annotations to those done by Bethany Curtis. I calculated our agreement score and Cohen's kappa. The agreement score was 60% and Cohen's kappa was 0.46 which means our level of agreement was weak. This meant the guidelines were not clear enough. The main issue that Beth noted and we discussed in the first version of the guidelines was the lack of explanation and elaboration for both the labels and the examples. Especially the argumentation label lacked explanation, which caused confusion and a lower agreement. The eventual changes that were made included more explanation for the labels argumentation and combination and more explanation for the given examples. 

**Main**

The revised guidelines were easier to apply, but as is with the nature of these kinds of labels and the complexity of human speech, an uncertaintly still existed. The argumentation label after the revisions not only said the speech could be an argument but also any subjective statement. That change made it easier to classify, for example, the following as argumentation:

"I entirely agree with the point that has been raised by my noble friend Lord Bledisloe. I infinitely prefer to come before the Minister than the agricultural committee."

This is does not contain a clear argument for or against something, which made it difficult to classify under the first version of the guidelines. But it is clear this is a subjective statement, and thus it can be classified under argumentation with the new guidelines. 

**AI statement**

No AI tools were used. 

**Copyright**

Copyright of the speeches:

Contains Parliamentary information licensed under the Open Parliament Licence v3.0.