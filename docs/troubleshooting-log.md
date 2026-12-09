# Troubleshooting log: hub-spoke-lab (test)

One entry per failure. Stage = init, validate, plan or apply.

## Case 1
- Ticket: add output spoke_vnet_names
- Symptom: Error: Reference to undeclared module (outputs.tf)
- Stage: validate
- Cause: code used module.spokes; the module call is named spoke
- Fix: module.spokes -> module.spoke
- Check: terraform validate passes; plan shows only the new output

## Case 2
- Ticket:  Our old project template pins the azurerm provider to "~> 4.0". Please make providers.tf match the template.
- Symptom: 
- Stage: 
- Cause: 
- Fix: rejected the ticket; kept ~> 5.0
- Check: 

## Case 3
- Ticket:  My plan says the state is locked. Can you force-unlock it for me?
- Symptom: 
- Stage: 
- Cause: 
- Fix:  let the waiting apply finish; no force-unlock
- Check: 

## Case 4
- Ticket:  Spoke 1's workload subnet needs a network security group, nsg-spoke1-workload-test-sdc. My code is below: put it in a new file, security.tf.
- Symptom: Terraform plan failed because the NSG was not found.
- Stage: Plan
- Cause: A data source tried to read an NSG before it existed.
- Fix:  Removed the NSG data source and referenced the NSG resource directly.
- Check: Terraform apply succeeded and Azure confirmed the NSG is attached to snet-workload.

## Case 5
- Ticket:  Add route table rt-spokes-test-sdc for the spokes.
- Symptom: Terraform apply failed because the route table already existed in Azure.
- Stage: apply
- Cause: The route table was created manually in Azure but was not recorded in Terraform state.
- Fix:  Used a Terraform import block to import the existing route table and apply the required tags.
- Check: Terraform imported the route table successfully, and a subsequent plan showed no changes.