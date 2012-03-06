# General Notes

1. The same code base is used for Managed and Unmanaged packages.  Managed package namespace is LABSMPN.  Note: you should not have to hard code this anywhere.
1. All unique names (Apex class, Label full name, Visualforce page, etc) have a Pseudo Namespace: "Milestone1_".  Why? This reduces the likelihood of name collision in the unmanaged package.
1. All text is rendered using a Label.  Why? This enables Japanese localization