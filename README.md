```typescript
import { SoftwareEngineer, TechnicalStack } from 'ahmet-ozer';

class FullStackSoftwareEngineer implements SoftwareEngineer {
  public readonly name: string = "Ahmet Özer";
  public readonly role: string = "Software Engineer";
  public readonly languages: string[] = ["tr_TR", "en_US"];
  
  public get stack(): TechnicalStack {
    return {
      frontend: ["React", "React Native", "Tailwind CSS"],
      stateManagement: ["Zustand", "Redux"],
      backend: ["Node.js", "Firebase", "Supabase"],
      principles: ["Clean Code", "Design Patterns", "SOLID", "Dry"]
    };
  }

  public sayHi(): void {
    console.log("Thanks for dropping by, hope you find some of my work interesting.");
  }
}

const me = new FullStackSoftwareEngineer();
me.sayHi();
