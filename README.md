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

- [Sample CSV](TMPD_sample_from_1111/sample.csv)
- [Corresponding image](TMPD_sample_from_1111/images/)

This sample illustrates the dataset structure and is not sufficient for benchmarking. Access to the remaining data is subject to the controlled-access procedure described below.

# Data Access

The complete dataset is not publicly downloadable because it contains social media content and potentially identifiable information.

We are preparing a controlled-access process for non-commercial research, subject to institutional review and applicable sharing permissions. Access applications are not yet open.

Once the process is operational, applicants will be required to:

Describe their research purpose, requested data, authorized users, and intended access period.

Complete and sign the approved Data Use Agreement.

Submit the application through an institutional email address.

Receive written approval before obtaining the authorized research release.

Contact: tongshiyu@stu.xjtu.edu.cn

Signing an agreement does not automatically grant access. Some fields or images may be withheld. Please do not submit signed agreements or personal information through public GitHub issues.

# Usage Restrictions

Approved users must comply with the signed Data Use Agreement. Unauthorized commercial use, redistribution, re-identification, and attempts to contact individuals represented in the dataset are prohibited.

Access does not transfer ownership of third-party content.

# Privacy and Contact

For privacy concerns or removal requests, contact tongshiyu@stu.xjtu.edu.cn. Please do not reproduce the affected content in public issues.

# Citation

Citation information will be added when the preprint identifier becomes available.
