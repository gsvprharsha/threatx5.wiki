# X5 Naming Convention Guide for APTs

The **X5 Naming Convention** is a structured framework designed to categorize and identify Advanced Persistent Threats (APTs) in a clear, consistent, and scalable way. This guide provides a detailed explanation of the naming convention, its significance, and how to use it when submitting details on new APT groups or malware.

As APTs evolve and grow more sophisticated, it becomes crucial for platforms like Threat X5 to maintain a robust system to track, catalog, and communicate information about these threats. The X5 Naming Convention allows users to easily search, organize, and reference APTs based on essential attributes, which enhances the overall user experience and streamlines threat intelligence sharing.

## Why is the X5 Naming Convention Important?
- **Consistency:** By providing a structured approach to naming APTs, the X5 Naming Convention ensures that every threat is consistently identified across the platform. This reduces ambiguity and allows users to easily understand and compare different threats.

- **Scalability:** As the number of APTs grows, the naming convention ensures that new groups or malware can be added without overlapping with existing codes. Each new threat is assigned a unique code based on a systematic structure, enabling the platform to handle a growing volume of data.

- **Quick Identification:** The X5 Naming Convention allows users to quickly identify key information about an APT just by looking at its code. Users can instantly know whether the threat is a hacker group or malware, its region of origin, the year it was discovered.

## X5 Naming Convention Structure

The X5 Naming Convention is composed of four key components, each of which provides specific information about the APT. The structure is as follows:

``X5-<Type><Region><Year>-<Unique Identifier>``

### 1. **Type (2 letters)**
This part of the code indicates whether the APT is a **Hacker Group** or **Malware**. The two-letter abbreviation allows users to quickly distinguish between these two categories:

- **HG**: Hacker Group
- **MW**: Malware

### 2. **Region (1 letter)**
The region identifies the geographical area where the APT is primarily based or where it predominantly operates. It may also indicate where the group is most active or where its attacks are most concentrated. 

The region code can be one of the following:

- **A**: Asia
- **E**: Europe
- **N**: North America
- **S**: South America
- **O**: Other (used for global, multi-region, or undetermined regions)
- **R**: Russia (for groups or malware originating from or targeting Russia)

### 3. **Year (4 digits)**
The year portion of the code indicates the year the APT was first discovered or became active. This helps track the evolution of APT groups and malware over time.

- Example: **2015** for a group discovered in or around that year.

### 4. **Unique Identifier (3 digits or letters)**
Each APT is assigned a unique identifier to distinguish it from others. This identifier is typically a sequential number or alphanumeric code that ensures no two APTs share the same code within the same year and region.

- Example: **001**, **A01**, **B13**
