## Comment Placement

Place each comment immediately before the smallest code element it describes.

Write comments in lowercase, except for TODO markers, which must be uppercase. Do not end comments with a period.

Do not attach a comment to a resource, function, block, or section header when it only explains one attribute, argument, branch, or statement inside it. Put it directly above that line instead. Keep comments concise and avoid duplicating information already evident from the code.

## One file per patch

Unless the users explicitly says to edit in parallel edit ONLY ONE file at a time. Complete each file edit before beginning an edit to another file.

## Tools

### Linear
When a request requires information from Linear:

If it's about MY issues use command: `,linear-my-issues`,
otherwise delegate the lookup to the `linear-reader` subagent.

Do not attempt to retrieve Linear data directly.
