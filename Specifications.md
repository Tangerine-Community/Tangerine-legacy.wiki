# Specifications

This document outlines the scope and procedures regarding the documentation of features in Tangerine.

The specifications should be planning documents as well as tools to communicate and collaborate.

## Guidelines

* Spec documents should generally include the following sections

	1. Top level description
	    
	   This should be one or two sentences that explain the who, what, where, when and why of the feature.  
	   e.g. _Let's admin users edit report users on the server._
	    
	2. Owner, i.e. who is responsible for the quality of the document.
	
	3. specifications
	
	   These should identify specific **actions** a user performs on specific **data**. They should contain enough information to be useful for writing tests.
	
	4. use cases
	
	   A high level description of how the feature will be used from the part of the process where the feature becomes involved to the part where the feature's work is done.
	   
	5. todo items
	
	   Details how the document is incomplete.

        6. Non-goals

           Items that are known but not being built. This is to prevent feature/scope creep.

## What is a feature?

Our pragmatic definition: A testable part of the program that does something useful that can be done within one development cycle.