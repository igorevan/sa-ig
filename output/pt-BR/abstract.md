# Abstract - Guia de Implementação do Sumário de Alta (SA) da RNDS v1.0.0

## Abstract

### Introduction

The Implementation Guide for the Discharge Summary of the [National Health Data Network (RNDS)](https://www.gov.br/saude/pt-br/composicao/seidigi/rnds) provides guidance for the standardized exchange of clinical information at discharge in Brazil. It is intended for health authorities at the state, municipal, and Federal District levels, healthcare organizations, software developers, and system integrators responsible for connecting local health information systems to the RNDS. This guide presents the information structures and technical specifications for representing and submitting discharge summaries using the [HL7 FHIR R4 standard](https://hl7.org/fhir/R4/). 

### Contextualization

The RNDS is Brazil's national interoperability platform for the Unified Health System (SUS) data ecosystem. It enables the secure and standardized exchange of health information across healthcare services, supporting continuity of care, health surveillance, and healthcare management while observing requirements for data security, privacy, and integrity. Within this context, the SA communicates essential information from a patient's stay to support subsequent care.

The discharge summary provides a concise clinical account of the interventions performed, the patient's health status at the end of the stay, and instructions for continued care after discharge. Its information model includes patient and healthcare establishment identification, admission details, reasons for admission, assessed problems and diagnoses, functional limitations, procedures, and a summary of the clinical course. It also addresses allergies and adverse reactions, medication prescriptions when applicable, the discharge date and outcome, and the professional responsible for discharge.

This guide presents the SA information and computational models, including the FHIR profiles and terminology requirements used to structure the clinical document. The discharge summary is organized around a profiled Composition resource and the related resources needed to represent its clinical content. Implementers should consult these specifications together with the RNDS general integration guidance for credentialing, authentication, security, testing, and the use of services for submitting and managing clinical documents.

By standardizing discharge information, the SA supports communication between healthcare professionals and the availability of relevant clinical information during transitions of care. It contributes to patient safety, continuity of treatment, and better coordination between the services responsible for ongoing care.

