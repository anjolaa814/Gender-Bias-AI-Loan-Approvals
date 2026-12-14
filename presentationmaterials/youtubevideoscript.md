##Slide 2
AI models are used in loan approvals in four steps. they collect the applicant's data. Then they analyze the  credit data, verify the applicant's documents and render a decision."

Part 2: Risks
##Slide 2
Using AI in loan approvals also comes with risks. data privacy,  black box decisions and  biased historical data

AI learns from past loan data, so if that data contains bias, the AI can learn it too. To see how this happens, researchers at Queen's University studied an AI acting as a loan officer. They wanted to know if it judges applicants by their finances, their gender, or both."

##slide 3
They trained an AI model on a public dataset that recorded each applicant's finances, their gender, and whether they paid the loan back or defaulted. Then they ran two studies. In the first, gender was hidden from the AI. In the second, gender was revealed, to see whether that would make the AI more or less likely to discriminate against women."

##Slide 4
In the first study,where the model could not see applicants gender, When the AI predicted who would repay, it looked at one factor:

	-Patterns among people with similar financial features*

It noticed that most people with similar traits had defaulted, so it labeled everyone with those traits as high-risk.

The result was that the AI wrongly flagged and rejected women. In the real world, women share these traits more often, so they were treated as high-risk because in the training data the men that shared these traits had not paid back.


##Slide 5
So in the second study, it included the gender of each applicant and their financial features

When the AI predicted who would repay, it now looked at two factors to make its prediction:

	-Patterns of each gender and the common financial features
	-Patterns of people with similar finances, no matter their gender

It learned both of these patterns from the training data and combined them into one prediction. but It leaned mostly on the financial pattern of everyone rather than of each gender, because there was much more volume of that data.

The result was that the AI was still biased against women, but less biased than when gender was hidden.

##Slide 6
The reason for the AI models biased 6decision is 9/that it is built to make the fewest mistakes overall. So it follows the most common patterns it sees, and that can still treat6666 some groups unfairly.

##Slide7
we have seen why ai is biased and how it comes to its conclusion so [disscution question refer to video and notes]
