Snippets are meant to be used for code that is to be used in different parts of a site. They are based on the [[MgdSchema]] `midgard_snippet`, are organized in [[Snippetdirs]] and can be included from [Style Elements](Style_Elements) or [Page Elements](Page_Elements) with [`mgd_include_snippet`](mgd_include_snippet).

Usage
-----

In [[MidCOM]], Snippets can be used to overwrite a [Component](MidCOM Components)'s default configuration and [Datamanager](MidCOM_Datamanager) Schemas. In older MidCOM versions (`midcom-db`), the entire MidCOM framework and its Components were available as Snippets residing in the database.

Apart from that, they usually hold functionality that should be available in different parts of the web site. For example, custom filters for the [Midgard Formatting Engine](Midgard_Formatting_Engine) can be defined here.
