---
description: 'Category: Misc (OSINT)'
---

# Cute Otters

## Description

```
otters are cute, aren't they? Find out where I took this pic

Hint: what's the name of the campus on the right?

Example flag: bctf{science_centre_singapore}
```

## Walkthrough

We're provided with a single image of a junction, with some crudely-drawn arrows pointing towards a family of otters.

<figure><img src="../../.gitbook/assets/image (504).png" alt=""><figcaption></figcaption></figure>

In the photo, we see three unique landmarks to help us identify the location:

* The construction site's barriers
* The sign pointing towards Punggol Park
* A line of flags, including one that looks suspiciously like the ITE logo

<figure><img src="../../.gitbook/assets/image (506).png" alt=""><figcaption></figcaption></figure>

<figure><img src="../../.gitbook/assets/image (507).png" alt=""><figcaption></figcaption></figure>

We can search by ITEs, and check each one manually since there's only 3 in the country. Eventually we'll land on ITE Central, and notice that this particular location matches the photo and its 3 landmarks

<figure><img src="../../.gitbook/assets/image (508).png" alt=""><figcaption></figcaption></figure>

The flag here would therefore be `bctf{ite_college_central}`
