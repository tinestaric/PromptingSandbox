# Visser & Smit Hanab (VSH) Development Request: Service & Maintenance Domain Optimization

## Problem Description
Visser & Smit Hanab (VSH) has identified several improvement points within the 4PS Construct's Service & Maintenance domain, specifically related to the SUP Recording and SUP Production screens. The goal is to reduce repetitive manual tasks and enhance the ability to sign and email production recordings, aiming to simplify user actions.

## Value Proposition
- Minimize manual actions required in SUP recording/production.
- Expedite the import process for SUP recording lines.
- Enhance overall user interaction.

## Business Value for 4PS
- Improve user engagement by decreasing manual input efforts.
- Leverage improvements to benefit any customer utilizing Service & Maintenance SUP functionalities.

## Epic Goals
- Implement improvements to SUP screens and functionality to reduce manual processes and improve user interactions for Service Coordinators.

## Success Metrics
1. Facilitated and expedited SEP line imports.
2. Enabled adjustment of predefined unit prices.
3. Reduced navigation screens for Alternative Unit Price management.
4. Minimized clicks needed for changing the bill-to customer on the SUP screen.
5. Enabled digital signing of SUP production.
6. Facilitated direct emailing of SUP production from within 4PS Construct.
7. Implemented a 'full-copy' action for easier duplication of SUP production.

## User Stories and Implementation Details

### User Story 1: SEP Recording Import
- **Objective**: Enable importing of SEP recording data via CSV file to eliminate manual Excel copy/paste tasks.
- **Solution**:
  - Add an `Import Recording` button to `SUP Recording Lines` page for initiating CSV imports.
  - Design a popup to enrich import data with additional order and reference information.
  - Import data is enriched by user input and combined with CSV data.
- **Testing Considerations**: Evaluate the usability of Excel's 'edit in Excel' function as an alternative.

### User Story 2: Change Unit Price
- **Objective**: Allow modification of Unit Prices across all involved party price books.
- **Solution**:
  - Introduce `Allow Changing Unit Prices` Boolean in Service Price Book.
  - Allow price edits conditionally based on this setting.
  - Log changes with timestamp and user details.
- **Additional Notes**: Retire `Allow Internal SUP Line Modif.` in favor of new functionality.

### User Story 3: Alternative Unit Price Code
- **Objective**: Remove redundant pop-ups when duplicating Alternative Unit Price codes.
- **Solution**: Eliminate the non-informative pop-up to streamline the process.

### User Story 4: Bill-to Customer No on SUP Production
- **Objective**: Enable seamless changes to the Bill-to Customer code.
- **Solution**: This task is deemed unachievable due to technical constraints with flowfields.

### User Story 5: Signature for SUP Production
- **Objective**: Facilitate digital signing of SUP Production using the 4PS Signature Pad.
- **Solution**:
  - Create a `Signature` button on SUP Production Card.
  - Develop a new table/page for SUP Production signatures.
  - Utilize `4PS Signature Pad W1` extension.
- **Business Logic**: Signatures are restricted to the Proposal status and each SUP must have only one signature.

### User Story 6: Email SUP Production
- **Objective**: Enable direct emailing of SUP Production from 4PS Construct.
- **Solution**:
  - Develop a new email action for sending SUP productions.
  - Attach SUP Production reports to emails automatically.
  
### User Story 7: Copy SUP Production
- **Objective**: Simplify the duplication of an entire SUP Production.
- **Solution**:
  - Add a `Copy SUP Production` action to duplicate both the header and lines.

## Testing and Documentation
- **Internal Testing**: Conducted alongside customer demonstrations.
- **Live Testing**: Planned with VSH for verification of user stories.
- **Documentation**: Comprehensive documentation and training materials are included.

## Localization
- The improvements are applicable within the existing NL localization setting.

## Conclusion
The reported optimization points are poised to significantly improve user workflow within the SUP Recording and SUP Production functionalities by minimizing manual intervention and enhancing system efficiency.