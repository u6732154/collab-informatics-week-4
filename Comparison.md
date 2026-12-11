# Week 4: XML vs JSON comparison

Team members: Min Thant Naing , Aung Khant Hein

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: As attributes on the opening tag, for example `<patient id="P-101" status="critical">`.
- JSON: As ordinary key-value pairs inside the patient object, for example `"id": "P-101"` and `"status": "critical"`.

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: An `<allergies>` wrapper element containing one repeated `<allergy>` element per item (`<allergy>penicillin</allergy>` and `<allergy>latex</allergy>`).
- JSON: A single array of strings, `"allergies": ["penicillin", "latex"]`.

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 925 characters
- patients.json minified: 573 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

The indented version contains extra spaces, tabs and line breaks that make it easy for people to read but carry no data. Minifying removes all of that whitespace, which cuts the size by about 38%. A web API would usually send the minified version because smaller responses transfer faster and use less bandwidth, and JSON.parse() doesn't need the formatting.

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON needs nothing special: the `&` is written as is, `"Sepsis & dehydration"`. Inside a JSON string, only the double quote (`\"`), the backslash (`\\`), and control characters such as newline (`\n`) and tab (`\t`) must be escaped.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Min Thant Naing | `clinic.patients[0].allergies[1]` | `"latex"` |
| Aung Khant Hein | `clinic.patients[1].observations[0].value` | `118` |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

We would pick JSON for web apps and APIs because it is compact, maps directly onto JavaScript objects and arrays, and is parsed with a single JSON.parse() call. We would still pick XML for document-style content, or where attributes, namespaces, schema validation or established standards matter, such as many healthcare and enterprise systems.