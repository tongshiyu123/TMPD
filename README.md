# TMPD
Topic Multimodal Popularity Dataset

TMPD is a topic-centric multimodal dataset for temporal social media popularity prediction. It combines Weibo topic content and contextual attributes with 30-day popularity trajectories, supporting research on global popularity trends and local temporal fluctuations.

This dataset accompanies our manuscript:

GaL-TemPo: Dual-Horizon Multimodal Regression for Non-Stationary Social Media Popularity Prediction

📄 Paper: 

# Dataset Overview

TMPD is a topic-centric multimodal dataset for predicting how collective attention evolves over time. Unlike datasets centered on individual posts, TMPD treats a social media topic as the prediction unit, capturing attention associated with related posts, user interactions, and follow-up discussions.

Each topic is described through four complementary information sources:

- **Image** — representative visual content associated with the topic.
- **Text** — the topic title, topic content, and publisher name.
- **Category** — the topic category and the publication location of the publisher’s original post.
- **Metadata** — publication time, publisher follower and post counts, and topic title length.

Each topic is paired with a **30-day popularity trajectory**. Daily popularity is defined as the base-10 logarithm of the number of readings recorded during that day plus one, providing a sequence of temporal prediction targets rather than a single static popularity score.

# Public Example

This repository provides one reviewed real sample from TMPD, including a CSV record and its corresponding image.

- [Sample CSV](TMPD_sample/sample.csv)
- [Corresponding image](TMPD_sample/images/)

This sample illustrates the dataset structure and is not sufficient for benchmarking. Access to the remaining data is subject to the controlled-access procedure described below.

## Data Access

The complete TMPD dataset is not publicly downloadable because it
contains social media content and potentially identifiable information.
Access may be granted for approved non-commercial research, subject
to applicable permissions and a signed Data Use Agreement.

### How to Apply

1. Download the [TMPD Data Use Agreement](TMPD_DUA.pdf).
2. Complete the applicant information, research purpose, authorized
   users, and proposed access period.
3. Sign the agreement and obtain the required signature from the
   responsible investigator or authorized representative.
4. Send the signed PDF to **tongshiyu@stu.xjtu.edu.cn** with the
   subject **TMPD Data Access Request**.

Applications are reviewed before access is granted. Approval is
specific to the research purpose, authorized users, access period,
and data scope. Some fields or images may be withheld.

Signing the agreement does not automatically grant access.
Approved applicants will receive access instructions by email.

**Do not submit signed agreements, personal information, or download
credentials through public GitHub issues.**

# Usage Restrictions

Approved users must comply with the signed Data Use Agreement. Unauthorized commercial use, redistribution, re-identification, and attempts to contact individuals represented in the dataset are prohibited.

Access does not transfer ownership of third-party content.

# Privacy and Contact

For privacy concerns or removal requests, contact tongshiyu@stu.xjtu.edu.cn. Please do not reproduce the affected content in public issues.

# Citation

Citation information will be added when the preprint identifier becomes available.
