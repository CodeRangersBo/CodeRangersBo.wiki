# Swagger Report

![Screenshot 2020-12-04 074639](https://user-images.githubusercontent.com/49005725/101160892-285fc200-3606-11eb-99a6-a963886ea717.png)

![Screenshot 2020-12-04 074856](https://user-images.githubusercontent.com/49005725/101160905-2c8bdf80-3606-11eb-8971-fe91c12f5f89.png)

~~~
{
  "openapi": "3.0.0",
  "info": {
    "title": "Presentación y Aprobación de Programas de Seguridad y Salud en el Trabajo",
    "description": "Aplicación que permite enviar programas de seguridad y salud en el trabajo al Ministerio de Trabajo, Empleo y Prevención Social parapoder ser aprobados o rechazados.",
    "contact": {
      "name": "CodeRangers",
      "url": "https://github.com/CodeRangersBo/CodeRangersBo/wiki"
    },
    "version": "1.0.0"
  },
  "servers": [
    {
      "url": "https://coderangersproject.firebaseio.com"
    }
  ],
  "paths": {
    "/historial/{ownerId}": {
      "get": {
        "tags": [
          "Empresa",
          "Auditor"
        ],
        "description": "Se obtienen los formularios de la empresa que han sido enviados",
        "parameters": [
          {
            "in": "path",
            "name": "ownerId",
            "required": true,
            "schema": {
              "type": "string",
              "example": "reoIOFJ6D8dIOek"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Succesful Request",
            "content": {
              "application/json": {
                "schema": {
                  "type": "array",
                  "items": {
                    "properties": {
                      "estado": {
                        "type": "string",
                        "example": "En espera"
                      },
                      "negocio": {
                        "type": "string",
                        "example": "Cafe"
                      },
                      "ownerId": {
                        "type": "string",
                        "example": "reoIOFJ6D8dIOek"
                      },
                      "sucursal": {
                        "type": "string",
                        "example": "Prueba"
                      }
                    }
                  }
                }
              }
            }
          }
        }
      }
    },
    "/historial": {
      "post": {
        "tags": [
          "Empresa"
        ],
        "description": "Enviar un formulario con el programa para ser aprobado",
        "requestBody": {
          "required": true,
          "content": {
            "appliication/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "ownerId": {
                    "type": "string",
                    "example": "oaSUiofa7aSD"
                  },
                  "direccion": {
                    "type": "string",
                    "example": "Achocalla"
                  },
                  "estado": {
                    "type": "string",
                    "example": "En Espera"
                  },
                  "negocio": {
                    "type": "string",
                    "example": "Educación"
                  },
                  "nombre": {
                    "type": "string",
                    "example": "UPB"
                  },
                  "propuesta": {
                    "type": "string",
                    "example": "<p>ewqeqweq</p>\\n"
                  },
                  "requisitos": {
                    "type": "string",
                    "example": "prueba"
                  }
                }
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "Created"
          }
        }
      }
    },
    "/historial/{id}": {
      "delete": {
        "tags": [
          "Empresa"
        ],
        "parameters": [
          {
            "in": "path",
            "name": "id",
            "required": true,
            "schema": {
              "type": "string",
              "example": "reoIOFJ6D8dIOek"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Deleted"
          }
        }
      },
      "put": {
        "tags": [
          "Auditor",
          "Empresa"
        ],
        "parameters": [
          {
            "in": "path",
            "name": "id",
            "required": true,
            "schema": {
              "type": "string",
              "example": "reoIOFJ6D8dIOek"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Change Succesful"
          }
        }
      }
    }
  }
}
~~~