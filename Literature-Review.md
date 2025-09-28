## Review of Prior Work

[introduction]

[every major work has it's own paragraph]

Gradon [3] described the impact of ChatGPT and other LLMs on cybercrimes, specifically for disinformation and phishing campaigns. Over the last decade there has been a shift to professional, state-sponsored disinformation campaigns following the Gerasimov doctrine, which aims to undermine the legitimacy of a government to its citizens, during the events of the COVID-19 pandemic, the last few US elections, and the ongoing Ukraine war. Due to the vast amount of datasets that these LLMs are trained on, threat actors can generate realistic emails and scenarios which incorporate a variety of social engineering techniques while also using correct grammar and spelling. There are restrictions in place to prevent the generation of harmful content, however Gradon easily bypassed it by restructuring the prompt to indicate it was for educational purposes. This work is beneficial because it analyzes the variety of different social engineering techniques used in these generated phishing emails, however it focuses primarily on the use of LLMs and does not investigate the phishing emails based on the industry that it is targeting.

Çolhak, Ecevit and H. Dağ [4] created a phishing dataset and trained a model with it using convolutional neural networking (CNN). Due to the absence of a standard, up to date dataset for phishing, the MTLP dataset was created. It contains over a hundred thousand benign and phishing websites, including raw data and screenshots of the websites. The model utilized a variety of frameworks to promote learning in the model and then was given a portion of the MTLP dataset to initially train on. After determining that DenseNet was the most accurate framework for the model, the entire dataset was given to the model to train upon, eventually resulting in 94%-95% accuracy, recall, precision, and F1 scores. This work is beneficial because it provides a list of phishing datasets and offers some insights to phishing websites and emails, the study primarily focuses on the development of the learning model rather than the structure of the phishing attacks themselves.

Legg and Blackman [5] created visualizations of how a targeted phishing campaign in a University setting spread, to understand the speed and variety of how it spread in a controlled environment. This is similar because it uses familiar things like emails from known contacts to get a victim’s attention with a very simple and short email body. Graphical models over time were able to show the amount of emails sent vs those received, and are helpful for educating the public on how phishing campaigns like this work. This work is beneficial because it uses a collected dataset to analyze the spread of a targeted phishing campaign, but it does not go into how the body of an email in campaigns like this can be constructed to target a specific industry

Hoheisel, Raphael, et al [6] analyzed various phishing emails and phishing campaigns in the context of the Covid-19 Pandemic. This included an analysis of the content of phishing emails in association with the pandemic, as well as the dates and times these emails were most prolific. This analysis was limited to the Netherlands, and among other things they found that the times large campaigns were launched coincided with the common Dutch workday times, and were less active during weekends. In regards to specific events, some phishing emails or campaigns selling masks or targeting health-related products coincided with official government announcements regarding the pandemic, but were not always directly correlated. This work is beneficial because it analyzes a similar style of email and campaign; that being one that targets a specific event or industry. There is a similarity here of the design of these campaigns to one designed for the healthcare industry in general, and the idea behind such a structure is related for both things. However, similar to the last source, this work does not identify a single industry to analyze targeted phishing campaigns of. The closest would be the healthcare industry, but this does not look at other industries like banking or energy.

## References

Lizzy: 

Damke, M. (2024, February 17). Project for malware & phishing email analysis | Home lab. Medium. https://medium.com/@mohitrdamke/project-for-malware-phishing-email-analysis-home-lab-by-mohit-damke-625535b79e3b

https://learn.microsoft.com/en-us/security/operations/incident-response-playbook-phishing

3. Gradon, K. T., et al. “Electric Sheep on the Pastures of Disinformation and Targeted Phishing Campaigns: The Security Implications of ChatGPT.” IEEE Security & Privacy, Security & Privacy, IEEE, IEEE Secur. Privacy, vol. 21, no. 3, May 2023, pp. 58–61. EBSCOhost, https://doi-org.cobalt.champlain.edu/10.1109/MSEC.2023.3255039.

4. F. Çolhak, M. İ. Ecevit and H. Dağ, "Transfer Learning for Phishing Detection: Screenshot-Based Website Classification," 2024
https://ieeexplore-ieee-org.cobalt.champlain.edu/document/10773490

5. Legg, Phil, and Tim Blackman. “Tools and Techniques for Improving Cyber Situational Awareness of Targeted Phishing Attacks.” 2019 International Conference on Cyber Situational Awareness, Data Analytics And Assessment (Cyber SA), Cyber Situational Awareness, Data Analytics And Assessment (Cyber SA), 2019 International Conference On, June 2019, pp. 1–4. EBSCOhost, https://doi-org.cobalt.champlain.edu/10.1109/CyberSA.2019.8899406.

6. Hoheisel, Raphael, et al. “The Development of Phishing during the COVID-19 Pandemic: An Analysis of over 1100 Targeted Domains.” Computers & Security, vol. 128, May 2023. EBSCOhost, https://doi-org.cobalt.champlain.edu/10.1016/j.cose.2023.103158.