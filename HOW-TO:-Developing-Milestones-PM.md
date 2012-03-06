## General Development Notes

1. All development should start with your own fork of Milestones-PM.  When you have completed development, submit a standard pull request.
1. The same code base is used for Managed and Unmanaged packages.  Managed package namespace is LABSMPM.  Note: you should not have to hard code this anywhere.
1. All unique names (Apex class, Label full name, Visualforce page, etc) have a Pseudo Namespace: "Milestone1_".  Why? This reduces the likelihood of name collision in the unmanaged package.
1. All text is rendered using a Label.  Why? This enables Japanese localization.
1. Before submitting, ensure you have scanned your code using [http://security.force.com](http://security.force.com).