# START READING HERE
This page explains how you should structure your thesis and is important in the sense that I will be evaluating your final thesis based on the criteria mentioned here, so you should pay close attention.

For each relevant chapter, there is first a short explanation of the purpose of the section, and sometimes followed by an example that illustrates the concepts and further reading. At the end of each chapter, I summarize the important points as badges you can earn that I consider when evaluating your thesis.

The order of the chapters presented here is also the order of the chapters in your thesis in 99% of cases. If you feel like there is a good reason to change the order, discuss it with me first and explain why you think so. Otherwise, I advise you to stick to the following order, because it makes both our lives easier: You have a pretty well defined structure that works for most research topics and I know what to expect and can more easily evaluate based on that.

That being said, let's get started :)

# Abstract
Every thesis, and every research paper, starts with an abstract. However, it is usually the last section you should write, since it summarizes everything.
The goal of the abstract is to give a short and complete summary of your research through the following points:
- **Background/Motivation:** Why did you study the problem?
- **Objective/Problem Statement:** What problem are you trying to solve?
- **Approach:** What have you done?
- **Results:** What have you found?
- **Implications:** What are the implications and your conclusions?

Results and Implications are especially important, and unfortunately, it is what most people miss (even many researchers!). Think of it as "spoilers" for your research. The categories should be roughly equally distributed, consist of only a few sentences (1~3), and follow the same order most of the time.

### Example from the SPARC paper
<img width="726" height="282" alt="grafik" src="https://github.com/user-attachments/assets/62844784-ed60-42d1-93c7-1a9e370e2ced" />

- **Background:** Pink
- **Objective/Problem Statement:** Yellow
- **Approach:** Blue
- **Results:** Green
- **Implications:** Red

### Structured Abstract
To avoid making mistakes and make it clear for the reader, you can use a _structured abstract_. In a structured abstract, you prefix each section with their respective category:

"**Background**: Recent research has demonstrated that large language models (LLMs) can support experts across various domains, including game design. **Objective**: In this study, we examine the utility of medium-sized LLMs..."

My advice for the thesis is to use a structured abstract. It's easiest for you since you have a given structure you just have to fill and I can just check whether the given categories are complete.

### Abstract Badges
- The abstract contains the categories motivation, objective, approach, results and implications.
- The categories are roughly equally distributed.
- The categories are presented in a sensible order.
- The length of the abstract is appropriate:
  - It contains all relevant information (not too short)
  - It does not contain any unnecessary information or does not go into too much detail (not too long)

# Introduction
Now unto the introduction. Just like the abstract, this section is mandatory for every paper and thesis. There are a few approaches to structure the introduction, but I am going to teach you my favorite one, since it's easy to understand and straight to the point:
- **Hook (Optional)**: What makes the problem exciting?
- **Motivation:** Why did you study the problem?
- **Problem Statement:** What problem are you trying to solve?
- **Contributions** How are you contributing to solving this problem?

If you read carefully, you might notice the two points motivation and problem statement are the same as the abstract, and you are right! They are similar, because the abstract summarizes your whole research, and these two points are very important in general. However, these points have a slightly different function in the introduction, which is described in the following.

## Hook (Optional)
Generally speaking, hooks are a story-telling technique to grab the consumer's attention, spark curiosity, and encourage them to keep reading, watching, listening, and so on. 
With a hook, you are trying to create an emotional resonance to make the consumer care about the problem. 

This can apply even for research papers or presentations!
Since we are creating awesome research papers that other researchers should read, we should also make them excited about reading what is coming next.
However, you have to be a bit careful not to go overboard with it, because we are still in a rather formal setting.

### Examples
Hooks can take many forms, such as starting with action, asking a thought-provoking question, using a shocking statement, or a captivating quote. 

Following up with the SPARC example:

<img width="712" height="85" alt="image" src="https://github.com/user-attachments/assets/aacd50d1-3a59-4ed6-b187-f558de5a77ee" />

I also like to come up with a situation that the reader is sure to have experienced themselves at some point, instantly creating the emotional connection:

<img width="360" height="134" alt="image" src="https://github.com/user-attachments/assets/ae708f7b-dfd5-4000-ba5d-3144768966fe" />


## Motivation
Compared to the abstract, where the motivation only consists of a few sentences, the motivation in the introduction should be 1~2 complete paragraphs. You start by describing the general research context together with relevant theoretical background and state of the art.
Then, you want to create a funnel from the general context to the problem statement. You can do that by pointing out the relevance of your study and showcase some achievements of former studies. The motivation ends with a gap in knowledge that motivates your problem statement directly. 

Simply put: You start broad and get more specific with each sentence.

This part of the introduction is also a good point for your first references to support your points. The stronger the references, the stronger you can support your motivation. (Check out the reference guide or ask me for more info on what makes a strong reference) (Still WIP)

### Example from SPARC
The example features the hook from earlier as blue. The broader research context starts green and slowly goes towards red as we get more specific and arrive at the problem.

<img width="610" height="274" alt="image" src="https://github.com/user-attachments/assets/5a08fcd0-8312-4062-9c0a-b64d4542a450" />

There are two things that you can notice here:
- This example showcases why the hook is optional. The introduction would function the same way without the hook (aside from some minor rewriting), but I personally think it adds an important layer to the document.
- While we try to create a funnel structure, the actual structure always depends on the problem! In this case, I tried to bring the two topics "conceptualization" and "LLMs as support tools" together by bridging the gap through game design documents. You could probably go the other direction as well. There are multiple solutions here!

## Problem Statement 
After the motivation, where you focus on describing how you arrived at the (more general) problem, here you define the actual problem statement as exactly as you can. 
This can be in form of research questions that your paper or thesis wants to answer.
For computer science heavy topics, I prefer a problem statement, since the "gap in knowledge" is actually more of a "gap in functionality", and at the end of day, research questions and problem statements are just a reformulation of the same thing.

However, you don't just state the problem, you phrase it as the thing that your research is setting out to solve. 

### Example from SPARC

<img width="719" height="89" alt="image" src="https://github.com/user-attachments/assets/f301056f-420b-4ddb-90d4-eb45a499071f" />

Now you might say "This is not very specific, we still don't know how we are going to solve the problem". Correct! That's what the next part is there for.

## Contributions
After stating the problem statement, you have to show the reader what you are doing in this research to solve the problem, and that is what your contributions are. 

To be exact, contributions are the novel insights, features, and findings that your research is contributing to the scientific community. But, due to the nature of research, they also end up being the things you are doing to solve the problem!

I simply do that by providing a list of bullet points to make each contribution as clear as possible. If something is not novel or not helping in solving the problem directly, I don't list it.

### Example from SPARC
The example includes the problem statement again for context.

<img width="716" height="233" alt="image" src="https://github.com/user-attachments/assets/54757283-bc8a-48fd-9e0c-3e29e23f0df2" />

After seeing this example, you might ask "Are the contributions just describing the structure of the paper an all sections? I have seen that in many papers." and the answer is a clear "No". There is no need to describe or even mention all the sections, because
1. In case of a thesis, there is a table of content that already covers the structure,
2. In case of a paper, the structure is more or less always the same or very similar,
3. Common sections, like Related Work or Conclusion, are not really contributions.

If you have seen a paper that describes the WHOLE structure in the introduction of a paper, or even worse a thesis, it was simply a waste of space and time. Don't do it :) (If you look closer, I also skipping section 3, because I simply introduce the hardware used in that section)

## Badges for the introduction:
- contains motivation
- contains problem statement
- contains contributions (not a thesis structure!)
- is at most 10% of the document
- a typical length is around 1-2 pages
- tip: you can go back to your research proposal and update your introduction

# Insert
The following sections are still a work in progress, but are going to be updated in the following weeks.

# Background
This is not "related work" :)

# Your Research
This part is a bit free. The structure mostly depends on the type of research, but there are commonalities. You typically describe your approach in detail and give relevant background information

## Methodology

## Results & Evaluation
Also depends on your research. 

# Discussion
Always necessary. Discusses your research with a critical eye. What went well, what went wrong? What are the strong parts and what are the weak parts? Are there ethical considerations or apparent flaws?

# Related Work
Situate and compare your own research and findings with works of others. Here, you don't just want to explain what other researchers did, but also how the research is connected to your own but also what makes you new and special and different.

1. You explain their research.
2. You say what you they did what you also did. "What we have in common"
3. You describe what makes your research unique/novel by showing what you did differently.

You do that for 2-3 categories, each with at least one paper.

# Future Work

# Conclusion

# References
scored on
- recency
- closeness
- peer reviewed
- high tier conference

## Things that will be added in the future (WIP)
- Don't include unnecessary stuff
- Include everything that you did that is of value (appendix, prompts, ...)
- Always reference figures (and general figure rules, and their value)
- Don't have header into header without a section in between
- references vs. footnotes