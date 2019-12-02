# ElectionGraph()
Description: Renders a results graph for a given election result set.

@param `{{electionDate: string, electionResults: [{ballot_id:number, election_id:string, issue_name:string, party:string, votes:number, winning_issue:number}]}}`  _props_ Election data object

@returns `{JSX.Element}` Graph UI Element, rendered with the [Victory](https://formidable.com/open-source/victory/) library.
