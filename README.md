# Food-Pantry-Inventory-Matcher
The Food Pantry Inventory Matcher empowers families to match their specific dietary restrictions in real-time. This platform turns community data into a bridge for food security.

# Short-Term Goal: 
Implement a user-friendly web application that lets families describe their dietary needs in plain language and get matched to nearby food pantries in the community with available inventory. Volunteers will keep the inventory up-to-date ensuring families are provided with the food they need. 

# Long-Term Goal:
This platform can be transformed into a real infrastructure tool adopted by food bank networks. A direct vision is a community-wide platform when every pantry in a region can maintain essential inventory when families can access it through web or message in any language. Any demand in food will be tracked becoming a policy tool shown to city officials and donors to identify any food insecurity gaps that exists and what's most needed in a certain community.

# Why This Project:
Pantries have food that goes unmatched to the families who need it not because the food isn't there, but because discovery is broken. Families don't know which pantry has what, and pantries don't know what families actually need. The current experience forces people into rigid form fields, English-only interfaces, and phone calls during business hours. This project replaces that friction with an interface that works for everyone. Coming from a journey where my parents struggled with the cost of food, I want to ensure no family faces the same barrier. Having the support, resources, and guidance of my community, I want this project to help families who were in my place. A system that’s not only powered by data but by the driving force of community unity designed to turn empathy into action and food security into a reality for all. 

# Technical Strategy:
This applicaiton works by teaching the computer to understand the meaning of words, not just by matching them. When a volunteer logs down data of the pantry inventory and when a family describes their needs, both get converted into a "meaning fingerprint" by a pretrained language model. The app then compares these fingerprints to find the closest match, for example "nothing with nuts" will correctly match with "peanut-free granola bars" even though none of the words are the same. Inventory fingerprints are calculated once and saved, so searches are near-instant. Any language is supported by automatically translating the family's input to English before the comparison happens. Over time, all the searches get grouped into patterns that show volunteers what families are most commonly looking for turning everyday usage into useful insight for stocking decisions and donor outreach.
