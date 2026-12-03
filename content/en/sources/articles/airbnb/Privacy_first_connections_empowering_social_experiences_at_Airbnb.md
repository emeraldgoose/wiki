---
title: "Privacy-first connections: empowering social experiences at Airbnb"
description: "How Airbnb built social features with privacy by design at their core, giving users control over their profile visibility"
tags: [source, airbnb, en]
locale: en
source_url: "https://airbnb.tech/data/privacy-first-connections-empowering-social-experiences-at-airbnb"
blog: airbnb
published: "2026-04-16"
---

# Privacy-first connections: empowering social experiences at Airbnb

**Source**: [airbnb](https://airbnb.tech/data/privacy-first-connections-empowering-social-experiences-at-airbnb)  
**Date**: 2026-04-16  
**Published**: 2026-12-03

## Introduction

At Airbnb, our hosts and guests form the heart of our community. As shared by CEO Brian Chesky, we're evolving into a more social ecosystem. Airbnb Experiences now highlight the people involved as much as the activity. Guests can see Who's going on an Experience, message co-guests directly, and view people they've met through the Connections section in their Airbnb profile. Guests are able to choose to share their profile for each new Experience. Guests who choose not to share their profile will not have their photo or profile info shared with others outside of their travel group before or during the experience. Our goal is to foster meaningful connections while giving guests control over their privacy.

**Guests can choose whether to share their profile with other co-guests when booking an Experience.**

In this post, we'll share how we built new social features with privacy by design at their core. You'll learn about our approach to user privacy, the technical decisions we made, and how we're empowering guests to control their visibility every step of the way.

## Users vs. Profiles: Why We Separate Them

At Airbnb, building trust while protecting privacy is fundamental. To achieve this, we've made a clear distinction between the concepts of User and Profile.

### User vs. Profile Definitions

**User** represents the complete, internal record we hold about an Airbnb user, including names, email addresses, phone numbers, and account details. This is the information we collect and use when providing our services.

**Profile** includes a subset of information about a User and is their public-facing representation. The information displayed on a Profile varies based on whether the user is a host, guest, or both. Users can choose to add as much or little to their profile as they see fit.

For example, as a guest, you might need your host's phone number for check-in, but other guests reading your review after the stay shouldn't see any of your contact info.

### Multiple Profiles per User

One user can have multiple profiles. For example:

- **Host Profiles**: For prospective guests to learn more about the host they'll be staying with
- **Guest Profiles**: For hosts to learn more about the guests they will be hosting
- **Experience-specific Guest Profiles**: Manages how a guest's profile information is shown to other guests on that experience outside their travel group

If a guest chooses not to share their profile, their profile will not be viewable by others looking to book the Experience. Only their first name will be visible to other guests on the Experience outside of their travel group.

**How an Experience-specific guest profile will look if the guest chooses to be private**: Only the first name of the Profile is visible to other co-guests.

## How We Enable This: Separate Identifiers

To deliver this context-aware experience, we've introduced two distinct types of identifiers:

1. **User ID**: Represents the internal user entity
2. **Profile ID**: Identifies how that user appears in a specific context

Each user will only have one User ID, but could have multiple Profile IDs that are used in different contexts. By decoupling these, we enable:

### Context-Awareness
Each profile is visible only where it's relevant. Your host profile appears to guests looking at your listing, while your guest profile appears to hosts when you book their property.

### Flexible Representation
Guests can choose how they appear to other guests on each Experience. They can be fully visible with photos and details, or minimally visible with just a first name.

### Privacy Controls
By decoupling the User ID and Profile ID, we put mitigations in place to make it more challenging to link profiles across contexts. This prevents someone from connecting your different social identities.

### Real-World Example

Let's say Marie chooses to attend an Airbnb Experience called "Pasta Making with Nonna" and decides to remain private. We will create Profile A for Marie, associated with "Pasta Making with Nonna," which will only surface her first name and will not include her profile photo.

If Marie also attends an Airbnb Experience called "Goat Yoga," we will create a separate Profile B for her associated with "Goat Yoga." If Marie opts-in to social features on the "Goat Yoga" Airbnb Experience, other co-guests will be able to see her profile photo, guest stats, and other "About me" information, which she can curate from her Profile edit page.

If Alex also attends the Airbnb Experience "Goat Yoga," he will see Marie's full Profile B. If Alex happens to browse "Pasta Making with Nonna," however, he won't see Marie's profile photo in the "Who's going" list. As a result, Alex will not know that Marie from the "Goat Yoga" Airbnb Experience will be attending the "Pasta Making with Nonna" Airbnb Experience as well.

**The "Who's Going" list displays other guests attending an Experience before you book.**

### Host-Guest Separation

As another example, say Alex is a host of a mountain cabin in the Swiss Alps. When he attends the "Goat Yoga" Experience as a guest, his host profile remains separate from his guest profile for that Experience. This means that fellow guests like Marie won't be able to tell that Alex also hosts a cabin in the Alps, because Alex's host profile and guest profile are not linked.

If Marie later searches for places to stay in the Swiss Alps, she might come across Alex's cabin listing. However, if Alex has chosen to remain private on the "Goat Yoga" Airbnb Experience, Marie will only see his first name, and won't be able to know that his guest profile on "Goat Yoga" and his host profile for the mountain cabin represent the same person.

**Options for guests to control whether their profile should be visible or not for an Experience.**

## Permissions

Airbnb users interact with a range of people: fellow travelers, hosts, Airbnb support personnel, and more. Each interaction requires the right privacy boundaries. We use least-privileged access to ensure everyone sees only the data they need.

### Himeji Authorization System

To manage these permissions, we use Himeji, our in-house authorization system. Himeji enforces access controls at the data layer, ensuring privacy and security beyond just the user interface. One of Himeji's key optimizations is its ability to perform configurable relation denormalization at write time, when profile information or permissions change. This makes permission checks at read time extremely fast and scalable, enabling users to have a seamless experience even as privacy needs grow more complex.

## Implementation

In order to launch, work was needed to ensure that Airbnb's platform utilized the right identifier in the right context.

### 1. Automated Auditing

We developed Python scripts to audit the codebase, searching for known patterns associated with user data access. This gave us a comprehensive list of candidate locations that needed to be updated.

### 2. Determining Team Ownership

Our scripts mapped each finding to the owning team via the directory structure. This let us assign migration work directly and efficiently, ensuring that the teams most familiar with each codebase component handled the updates.

### 3. Manual Review for Context

Code owners manually reviewed findings, determining whether each instance was internal-only or externally used. This hands-on review layer was critical for accuracy and confidence, ensuring we didn't break existing functionality while implementing the new privacy controls.

### 4. AI-Powered Refactoring

We leveraged AI-powered refactoring tools to suggest code changes based on our audit findings. However, engineers always remained in the loop by reviewing, refining, and applying code updates, which ensured correctness and protected nuanced business logic.

### 5. Company-Wide Collaboration

Perhaps the most important ingredient was company-wide alignment. Teams across Airbnb (engineering, product, privacy, legal, and beyond) came together with a shared mission. This collective commitment ensured that privacy considerations were embedded throughout the development process, not just added as an afterthought.

## Technical Architecture

### Profile Management System

Our profile management system handles the creation, linking, and visibility control of multiple profiles per user:

1. **Profile Creation**: When a user joins an Experience, a new profile is created with appropriate visibility settings
2. **Profile Linking**: All profiles are linked to the same underlying User ID for consistency
3. **Visibility Control**: Each profile has configurable visibility settings that determine who can see it
4. **Data Minimization**: Only necessary information is displayed based on the context

### Privacy Controls

We implemented several layers of privacy controls:

1. **Contextual Visibility**: Profiles are only visible in relevant contexts
2. **Opt-In Sharing**: Users must explicitly choose to share their profiles
3. **Data Minimization**: Only essential information is shared
4. **Temporal Controls**: Users can control when their profiles are visible
5. **Group-Based Visibility**: Different visibility settings for different groups of users

### Performance Considerations

Given the scale of Airbnb's platform, performance was a critical consideration:

1. **Caching**: Profile data is cached at multiple levels to ensure fast access
2. **Indexing**: Appropriate indexes are maintained for quick profile lookups
3. **Batch Processing**: Bulk operations are used for profile updates
4. **Asynchronous Processing**: Non-critical profile operations are handled asynchronously

## User Experience Benefits

### Enhanced Privacy

Users have granular control over their personal information:

- **Contextual Sharing**: Share different information in different contexts
- **Temporary Profiles**: Create profiles for specific experiences that automatically expire
- **Selective Visibility**: Choose exactly who can see what information
- **Easy Management**: Simple interface for managing privacy settings

### Improved Social Connections

Despite the privacy controls, users can still build meaningful connections:

- **Controlled Discovery**: Find and connect with like-minded people
- **Safe Interaction**: Communicate with other users while maintaining privacy
- **Relevant Sharing**: Share appropriate information in relevant contexts
- **Trust Building**: Gradual sharing builds trust over time

### Business Benefits

The privacy-first approach also benefits Airbnb's business:

- **Increased Trust**: Users feel more comfortable sharing and connecting
- **Higher Engagement**: Better privacy controls lead to more platform usage
- **Regulatory Compliance**: Built-in privacy features help meet regulations
- **Competitive Advantage**: Privacy-by-design is increasingly important to users

## Challenges and Solutions

### Challenge: Profile Linking

**Problem**: Users might try to link different profiles to discover someone's identity across contexts.

**Solution**: We implemented technical and procedural measures to make profile linking difficult:
- Different profile IDs for different contexts
- Limited information shared across profiles
- Monitoring for suspicious linking behavior
- Clear user communication about privacy boundaries

### Challenge: Performance at Scale

**Problem**: Managing multiple profiles per user at Airbnb's scale could impact performance.

**Solution**: We optimized the system through:
- Efficient database design
- Caching strategies
- Asynchronous processing
- Regular performance monitoring and optimization

### Challenge: User Understanding

**Problem**: Users might not understand the difference between User and Profile concepts.

**Solution**: We improved user education through:
- Clear documentation and help articles
- In-app guidance and tooltips
- Progressive disclosure of information
- User feedback collection and iteration

## Future Directions

We continue to evolve our privacy-first social features:

### Enhanced Privacy Controls

1. **AI-Powered Privacy Suggestions**: Machine learning to help users make informed privacy decisions
2. **Dynamic Privacy Settings**: Settings that adapt based on context and user behavior
3. **Privacy Analytics**: Insights into how users interact with privacy controls

### Improved Social Features

1. **Interest-Based Matching**: Better matching of users based on shared interests
2. **Enhanced Communication Tools**: Safer and more effective ways for users to connect
3. **Community Building**: Features that help build stronger communities while respecting privacy

### Technical Evolution

1. **Advanced Identity Management**: More sophisticated systems for managing digital identities
2. **Privacy-Preserving Technologies**: Implementation of technologies like zero-knowledge proofs
3. **Cross-Platform Integration**: Seamless privacy controls across all Airbnb platforms

## Conclusion

Our privacy-first approach to social connections represents a fundamental shift in how we think about user identity and privacy. By separating User and Profile concepts, we've created a system that allows users to control their visibility while still enabling meaningful social connections.

The key to our success has been:

1. **Clear Conceptual Separation**: Distinguishing between internal user data and public profiles
2. **Context-Aware Design**: Ensuring information is only shared where relevant
3. **User Control**: Empowering users to make their own privacy decisions
4. **Technical Excellence**: Building robust, scalable systems that respect privacy
5. **Cross-Functional Collaboration**: Bringing together teams from across the company

As we continue to evolve our platform, privacy by design will remain at the core of everything we do. We're committed to creating social experiences that are both engaging and respectful of user privacy, setting a new standard for how social platforms can balance connection and privacy.

This approach not only benefits our users but also strengthens Airbnb's position as a trusted platform that puts user privacy first. In an increasingly connected world, the ability to control one's digital identity while still participating in meaningful social interactions is more important than ever.