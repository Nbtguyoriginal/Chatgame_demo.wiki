```html
<style>
/* Styling for the Accepted and Declined sections */
.section-header {
    font-weight: bold;
    color: #2C3E50;
    border-bottom: 2px solid #3498DB;
    margin-bottom: 10px;
}

.criteria-list {
    list-style-type: disc;
    margin-left: 20px;
}

.response-message {
    border: 1px solid #ddd;
    padding: 10px;
    border-radius: 5px;
    margin-top: 10px;
}

.accepted-message {
    background-color: #EAF2F8;
    border-color: #3498DB;
}

.declined-message {
    background-color: #FDEDEC;
    border-color: #E74C3C;
}
</style>

<!-- Accepted Criteria Section -->
<div class="section-header">Accepted Criteria:</div>
<ul class="criteria-list">
    <li>Structured Format: The issue follows the provided template structure.</li>
    <li>Unique Content: The shared story offers a unique perspective.</li>
    <li>Progression: Stories that showcase farthest progression.</li>
    <li>Clarity: The details provided are clear and concise.</li>
    <li>Relevance: The content is relevant to the game and objectives.</li>
</ul>

<!-- Declined Criteria Section -->
<div class="section-header">Declined Criteria:</div>
<ul class="criteria-list">
    <li>Incomplete Format: The issue does not adhere to the template.</li>
    <li>Duplicate Content: The story is similar to previous ones.</li>
    <li>Lack of Details: The issue lacks essential details.</li>
    <li>Irrelevance: The content shared is not relevant.</li>
    <li>Inappropriate Content: The issue contains inappropriate content.</li>
</ul>

<!-- Response Messages -->
<div class="response-message accepted-message">
    :sparkles: **Thank you for sharing your story!** :sparkles:
    Your contribution has been reviewed and accepted. Stay connected!
</div>

<div class="response-message declined-message">
    :exclamation: **Thank you for your contribution.** :exclamation:
    After review, we've decided not to include your story. Please review the criteria.
</div>
