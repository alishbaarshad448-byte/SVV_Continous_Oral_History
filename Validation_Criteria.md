//Define Software Quality Validation Criteria

The following table identifies measurable software quality criteria for the Digital Oral History Archive.

Quality Attribute| Validation Criterion| Expected Result
Functional Correctness| Attempt to publish an interview without interviewee permission.| System must reject publication and display a permission error.
Security| Search for private or unpublished interviews using the public search feature.| Private interviews must not appear in public search results.
Functional Correctness| Submit an interview record with missing required information.| System must reject incomplete records and identify missing fields.
Reliability| Execute important operations such as adding, editing, publishing, and retrieving interviews repeatedly.| System must perform operations correctly without unexpected failures or data loss.
Performance| Search 10,000 interview records using 100 concurrent requests.| 95% of search requests should complete within 2 seconds.
Maintainability| Run automated code analysis and measure test coverage.| No new critical or high-severity issues should appear, and code coverage should be at least 80% for changed code.
Usability| Test whether administrators can add interviews and understand permission messages.| Users should complete tasks easily and understand validation messages.

Conclusion

These quality criteria help ensure that the Digital Oral History Archive is secure, reliable, efficient, easy to use, and functionally correct.