> _Note:_ this document is out of date.

### v0.1

This document is arranged with "inheritance." Assume any indented children also contain the attributes of their parents. `Tangerine` and `Tangerine Class` children show the differences between the two applications.

CouchDB

    {
        "_id" : "UUID"
    }

  Curricula (Tangerine Class)
   
    {
      "name"       : "String",
      "week"       : 0,
      "collection" : "curriculum"
    }

  Klass (Tangerine Class)
  
    {
      "curriculumId" : "(curriculum._id UUID)",
      "year"         : "(String)",
      "grade"        : "(String)",
      "stream"       : "(String)"
    }

  Student
  
    {
      "name"    : "(String)",
      "gender"  : "(String)",
      "age"     : "(String)",
      "klassId" : "(klass.id UUID)
    }

  Assessments

    {
      "name"         : "(String)",
      "assessmentId" : "(assessment._id UUID)",
      "group"        : "(String)",
      "collection"   : "assessment"
    }

  Subtest

    {
      "name"           : "(String) Student Information",
      "assessmentId"   : "(assessment._id UUID)",
      "collection"     : "subtest",
      "enumeratorHelp" : "Answer the questions below.",
      "studentDialog"  : "Please answer these questions.",
      "order"          : 0, 
      "prototype"      : "survey | grid | location | id | datetime | consent",
      "skippable"      : false
    }

    Prototypes
    
      Survey
      {
        "gridLinkId" : "(grid subtest._id UUID)"
      }
      
      Grid
      {
        "items"        : ["(String)", "...", "(String)"],
        "columns"      : 0,
        "autostop"     : 0,
        "timer"        : 0,
        "variableName" : "(String)",
        "randomize"    : (Boolean),       
      }
      
      Grid (Tangerin Class)
      {
        "captureLastAttempted" : (Boolean),
        "endOfLine"            : (Boolean)
      }
      
      Location
      {
        "provinceText" : "(String)",
        "districtText" : "(String)",
        "name" : "(String)",
        "schoolIdText" : "(String)",
        "schools" : [
          ["(province)", "(district)", "(name)", "(schoolId)"]
        ]
      }
      
      Consent
      {
        "prompt" : "(String) Does the participant consent?"
      }


  Questions

    {
      "type" : "single | multiple | open",
      "prompt" : "(String)",
      "hint" : "(String)",
      "linkedGridScore" : 0,
      "collection" : "question",
      "options" : [
        {"label" : "(String) Yes", "value" : "(String) 1"},
        {"label" : "(String) No", "value" : "(String) 0"},
        {"..."}
      ]
    }


  Results

    {
      "assessmentId": "(UUID) assessment._id",
      "assessmentName": "(String) Nicaragua: Diagnóstico de Lectura Inicial",
      "starttime": 1341334557042,
      "timestamp": 1341335258359,
      "enumerator": "(String)",
      "collection": "result",
      "subtestData": [
        {
          "name": "(String) Fecha y Hora",
          "prototype": "datetime",
          "subtestId": "(UUID) subtest._id",
          "data": {
            "year": "(String) 2012",
            "month": "(String) Jul",
            "day": "(String) 3",
            "time": "(String) 12:55"
          },
          "sum": {
            "correct": 1,
            "incorrect": 0,
            "missing": 0,
            "total": 1
          }
        },
        {
          "name": "(String) Ubicación de la Escuela",
          "subtestId": "(UUID) subtest._id",
          "prototype": "location",
          "data": {
            "province": "(String) Punto",
            "district": "(String) p",
            "school_name": "(String) Punto",
            "school_id": "(String) 12"
          },
          "sum": {
            "correct": 4,
            "incorrect": 0,
            "missing": 0,
            "total": 4
          }
        },
        {
          "name": "Identificación de Estudiante",
          "prototype": "id",
          "subtestId": "(UUID) subtest._id",
          "data": {
            "participant_id": "NSAFFG"
          },
          "sum": {
            "correct": 1,
            "incorrect": 0,
            "missing": 0,
            "total": 1
          }
        },
        {
          "name": "(String) Asegurar el Consentimiento Verbal",
          "prototype": "consent",
          "subtestId": "5bcd09d1-15c1-e32d-9fcd-903c5015a186",
          "data": {
            "consent": "yes"
          },
          "sum": {
            "correct": 1,
            "incorrect": 0,
            "missing": 0,
            "total": 1
          }
        },
        {
          "name": "(String)",
          "prototype": "grid",
          "subtestId": "(UUID) subtest._id",
          "variable_name": "subtraction",
          "data" : {
            "auto_stop": true,
            "attempted": 4,
            "items": [
              "incorrect",
              "incorrect",
              "incorrect",
              "incorrect",
              "missing",
              "missing",
              "missing",
              "missing"
            ],
            "time_remain": 57,
            "mark_record": [
              "1",
              "2",
              "3",
              "4"
            ],
          },
          "sum": {
            "correct": 0,
            "incorrect": 4,
            "missing": 4,
            "total": 8
          }
        },
        {
          "name": "(String)",
          "prototype": "survey",
          "subtestId": "(String) beb5242d-07fb-b2a1-63ff-4c3f9babebc2",
          "data": {
            "(String) word_prob1" : "1",
            "(String) word_prob2" : {
              "option1" : "checked",
              "option2" : "checked",
              "option3" : "unchecked"
            },
            "..." : "...",
            "(String) word_prob5": "not_asked"
          },
          "sum": {
            "correct": 5,
            "incorrect": 0,
            "missing": 0,
            "total": 5
          }
        },
        {
          "name": "Assessment complete",
          "subtestId": "result",
          "prototype": "complete",
          "data": {
            "comment": "(String)"
          },
          "sum": {
            "correct": 1,
            "incorrect": 0,
            "missing": 0,
            "total": 1
          }
        }
      ]
    } 
 