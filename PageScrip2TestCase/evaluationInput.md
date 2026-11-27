name: Recording
description: Test recording
start:
  profile: BUSINESS MANAGER
steps:
  - type: navigate
    target:
      - page: Sales Invoice List
    description: Navigate to Sales Invoices
  - type: page-shown
    source:
      page: Sales Invoice List
    modal: false
    runtimeId: b1l6
    description: Page <caption>Sales Invoices</caption> was shown.
  - type: invoke
    target:
      - page: Sales Invoice List
        runtimeRef: b1l6
      - action: Control_New
    invokeType: New
    description: Invoke New on <caption>New</caption>
  - type: page-shown
    source:
      page: Sales Invoice
    modal: false
    runtimeId: b1t7
    description: Page <caption>New - Sales Invoice</caption> was shown.
  - type: focus
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - field: Sell-to Customer No.
    description: Focus <caption>Customer No.</caption>
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - field: Sell-to Customer No.
    value: ""
    isFilterAsYouType: true
    description: Input <value></value> into <caption>Customer No.</caption>
  - type: page-shown
    source:
      page: lookup:Sell-to Customer No.
    modal: false
    runtimeId: b28v
    description: Page <caption>Select</caption> was shown.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - field: Sell-to Customer No.
    value: "10000"
    isFilterAsYouType: true
    description: Input <value>10000</value> into <caption>Customer No.</caption>
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - field: Sell-to Customer No.
    value: "10000"
    description: Input <value>10000</value> into <caption>Customer No.</caption>
  - type: page-closed
    source:
      page: lookup:Sell-to Customer No.
    runtimeId: b28v
    description: Page <caption>Select</caption> was closed.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: No.
    value: ""
    isFilterAsYouType: true
    description: Input <value></value> into <caption>No.</caption>
  - type: focus
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: No.
    description: Focus <caption>No.</caption>
  - type: page-shown
    source:
      page: lookup:No.
    modal: false
    runtimeId: b2au
    description: Page <caption>Select</caption> was shown.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: No.
    value: 1920-
    isFilterAsYouType: true
    description: Input <value>1920-</value> into <caption>No.</caption>
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: No.
    value: 1920-s
    isFilterAsYouType: true
    description: Input <value>1920-s</value> into <caption>No.</caption>
  - type: invoke
    target:
      - page: lookup:No.
        runtimeRef: b2au
      - repeater: repeater
    parameters:
      AlwaysCommit: true
    description: Invoke row on <caption>Item</caption>
  - type: page-closed
    source:
      page: lookup:No.
    runtimeId: b2au
    description: Page <caption>Select</caption> was closed.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: Quantity
    value: "3"
    description: Input <value>3</value> into <caption>Quantity</caption>
  - type: focus
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
    description: Focus <caption>Lines</caption>
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: Location Code
    value: ""
    isFilterAsYouType: true
    description: Input <value></value> into <caption>Location Code</caption>
  - type: page-shown
    source:
      page: lookup:Location Code
    modal: false
    runtimeId: b2bm
    description: Page <caption>Select</caption> was shown.
  - type: set-current-row
    target:
      - page: lookup:Location Code
        runtimeRef: b2bm
      - repeater: repeater
    targetRecord:
      relative: 1
    description: Set current row in <caption>Location</caption>
  - type: invoke
    target:
      - page: lookup:Location Code
        runtimeRef: b2bm
      - repeater: repeater
    parameters:
      AlwaysCommit: true
    description: Invoke row on <caption>Location</caption>
  - type: page-closed
    source:
      page: lookup:Location Code
    runtimeId: b2bm
    description: Page <caption>Select</caption> was closed.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: Shortcut Dimension 1 Code
    value: ""
    isFilterAsYouType: true
    description: Input <value></value> into <caption>Department Code</caption>
  - type: page-shown
    source:
      page: lookup:Shortcut Dimension 1 Code
    modal: false
    runtimeId: b2c6
    description: Page <caption>Select</caption> was shown.
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: Shortcut Dimension 1 Code
    value: ADM
    isFilterAsYouType: true
    description: Input <value>ADM</value> into <caption>Department Code</caption>
  - type: close-page
    target:
      - page: lookup:Shortcut Dimension 1 Code
        runtimeRef: b2c6
    description: Close page <caption>Select</caption>
  - type: input
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
      - page: Sales Invoice Subform
      - repeater: Control1
      - field: Shortcut Dimension 1 Code
    value: ADM
    description: Input <value>ADM</value> into <caption>Department Code</caption>
  - type: page-closed
    source:
      page: lookup:Shortcut Dimension 1 Code
    runtimeId: b2c6
    description: Page <caption>Select</caption> was closed.
  - type: focus
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - part: SalesLines
    description: Focus <caption>Lines</caption>
  - type: invoke
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - action: Release
    parameters: {}
    description: Invoke <caption>Release</caption>
  - type: invoke
    target:
      - page: Sales Invoice
        runtimeRef: b1t7
      - action: Post
    parameters: {}
    description: Invoke <caption>Post</caption>
  - type: page-shown
    source:
      page: null
      automationId: 8da61efd-0002-0003-0507-0b0d1113171d
      caption: Confirm
    modal: true
    runtimeId: b2cj
    description: Page <caption>Confirm</caption> was shown.
  - type: invoke
    target:
      - page: null
        automationId: 8da61efd-0002-0003-0507-0b0d1113171d
        caption: Confirm
        runtimeRef: b2cj
    invokeType: Yes
    description: Invoke Yes on <caption>Confirm</caption>
  - type: page-closed
    source:
      page: null
    runtimeId: b2cj
    description: Page <caption>Confirm</caption> was closed.
  - type: page-shown
    source:
      page: null
      automationId: 8da61efd-0002-0003-0507-0b0d1113171d
      caption: Confirm
    modal: true
    runtimeId: b2cp
    description: Page <caption>Confirm</caption> was shown.
  - type: invoke
    target:
      - page: null
        automationId: 8da61efd-0002-0003-0507-0b0d1113171d
        caption: Confirm
        runtimeRef: b2cp
    invokeType: Yes
    description: Invoke Yes on <caption>Confirm</caption>
  - type: page-closed
    source:
      page: null
    runtimeId: b2cp
    description: Page <caption>Confirm</caption> was closed.
  - type: page-closed
    source:
      page: Sales Invoice
    runtimeId: b1t7
    description: Page <caption>New - Sales Invoice - 102260 ∙ Adatum
      Corporation</caption> was closed.
  - type: page-shown
    source:
      page: Posted Sales Invoice
    modal: false
    runtimeId: b2cz
    description: Page <caption>Posted Sales Invoice - 103002 ∙ Adatum
      Corporation</caption> was shown.
